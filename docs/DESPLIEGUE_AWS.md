# Guía de Despliegue en AWS EC2 — AgroHydro 3D

Esta guía detalla los pasos para desplegar **AgroHydro 3D** en una instancia **AWS EC2** con Docker Compose, HTTPS mediante **Nginx + Let's Encrypt** y respaldos automáticos.

---

## 1. Requisitos de la Instancia AWS EC2

- **Sistema Operativo:** Ubuntu Server 24.04 LTS (64-bit x86).
- **Tipo de Instancia Recomendado:**
  - Mínimo cómodo para producción: **`t3.medium`** (2 vCPU, 4 GB RAM).
  - **Proyecto escolar / AWS Free Tier (`t3.micro`, 1 GB RAM):** sí puede funcionar, pero requiere crear **4 GB de memoria Swap** antes de levantar los contenedores (de lo contrario, la compilación de Next.js y los 8 servicios agotarán el 1 GB de RAM). Si tu cuenta permite **`t3.small`** (2 GB RAM), es mucho más fluida.
- **Almacenamiento EBS:** `40 GB gp3` (para imágenes Docker, PostGIS, rasters COG en MinIO y respaldos).
- **Security Group (Reglas de entrada):**
  - `22` (TCP / SSH): restringido a tu IP pública.
  - `80` (TCP / HTTP): `0.0.0.0/0` (redirección y validación Let's Encrypt).
  - `443` (TCP / HTTPS): `0.0.0.0/0` (acceso web seguro).
  - *No abras públicamente los puertos `5432`, `6379`, `9000`, `9001` ni `8081`.*

---

## 2. Preparar el Servidor (SSH en EC2)

Conéctate a tu instancia y actualiza paquetes junto con Docker, Git, Nginx y Certbot:

```bash
ssh -i tu-llave.pem ubuntu@TU_IP_PUBLICA

sudo apt update && sudo apt upgrade -y
sudo apt install -y git docker.io docker-compose-v2 nginx certbot python3-certbot-nginx
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
```

Cierra sesión y vuelve a entrar por SSH para aplicar el grupo `docker`.

### Si usas `t3.micro` (1 GB RAM) — Crear 4 GB de Swap
Ejecuta esto **antes** de `docker compose up`:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

*(Tip adicional para `t3.micro`: compila uno a uno si es lento con `docker compose build backend && docker compose build frontend` antes de `docker compose up -d`.)*

---

## 3. Clonar el Repositorio con Submódulos

```bash
git clone --recurse-submodules https://github.com/253464-Daniela/agro-hydro-3d.git
cd agro-hydro-3d
```

*(Si en algún momento actualizas código desde GitHub: `git pull --recurse-submodules && git submodule update --init --recursive`.)*

---

## 4. Configurar Variables de Entorno de Producción (`.env`)

Copia la plantilla y edita las credenciales:

```bash
cp .env.example .env
nano .env
```

Asegúrate de cambiar **todos** los secretos y URLs públicas:

```env
POSTGRES_USER=agrohydro
POSTGRES_PASSWORD=CAMBIA_ESTA_CONTRASENA_SEGURA
POSTGRES_DB=agrohydro_db
DATABASE_URL=postgresql+asyncpg://agrohydro:CAMBIA_ESTA_CONTRASENA_SEGURA@postgis:5432/agrohydro_db
DATABASE_URL_SYNC=postgresql+psycopg://agrohydro:CAMBIA_ESTA_CONTRASENA_SEGURA@postgis:5432/agrohydro_db

MINIO_ROOT_USER=agrohydro_minio_prod
MINIO_ROOT_PASSWORD=CAMBIA_ESTA_CLAVE_MINIO_SEGURA

# Genera una clave aleatoria de al menos 32 caracteres (ej. openssl rand -hex 32)
JWT_SECRET_KEY=REEMPLAZA_CON_CLAVE_LARGA_ALEATORIA_MIN_32_CHARS
DEBUG=false

# Dominio público HTTPS
CORS_ORIGINS=["https://agrohydro.tudominio.com"]
NEXT_PUBLIC_API_URL=https://agrohydro.tudominio.com/api/v1
NEXT_PUBLIC_TITILER_URL=https://agrohydro.tudominio.com/tiles
```

---

## 5. Archivo `docker-compose.override.yml` para Producción

En desarrollo, `docker-compose.yml` usa `.env.example` y expone puertos locales. En el servidor EC2 crea un `docker-compose.override.yml` para cargar `.env` y enlazar puertos solo a `127.0.0.1` (detrás de Nginx):

```yaml
services:
  postgis:
    ports: !override
      - "127.0.0.1:5432:5432"
  redis:
    ports: !override
      - "127.0.0.1:6379:6379"
  minio:
    ports: !override
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9001:9001"
  titiler:
    ports: !override
      - "127.0.0.1:8081:8000"
  backend:
    env_file: !override
      - .env
    ports: !override
      - "127.0.0.1:8000:8000"
  worker:
    env_file: !override
      - .env
  frontend:
    ports: !override
      - "127.0.0.1:3000:3000"
```

*(Si no tienes dominio y solo usarás la IP pública de EC2, sustituye `https://agrohydro.tudominio.com` por `http://TU_IP_PUBLICA` y abre el puerto `80` en Nginx.)*

---

## 6. Construir, Levantar e Inicializar Base de Datos

```bash
docker compose up -d --build
docker exec agrohydro_backend alembic upgrade head
docker exec agrohydro_backend python -m src.scripts.seed_admin
```

Verifica que los contenedores estén activos:

```bash
docker compose ps
```

> **Importante:** Inicia sesión con `admin@agrohydro.org` / `AdminAgro2026!` y cambia inmediatamente la contraseña desde el botón **Clave** en el encabezado.

---

## 7. Configurar Nginx como Reverse Proxy + HTTPS (SSL)

Crea la configuración del sitio en Nginx:

```bash
sudo nano /etc/nginx/sites-available/agrohydro
```

Pega el siguiente bloque (reemplazando `agrohydro.tudominio.com` por tu dominio o IP pública):

```nginx
server {
    listen 80;
    server_name agrohydro.tudominio.com;

    client_max_body_size 150M;

    # API FastAPI + SSE (/api/v1/jobs/{id}/events)
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    # TiTiler (opcional si se consulta directo)
    location /tiles/ {
        rewrite ^/tiles/(.*)$ /$1 break;
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $host;
    }

    # Frontend Next.js
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Activa el sitio y genera el certificado SSL gratuito con Let's Encrypt:

```bash
sudo ln -s /etc/nginx/sites-available/agrohydro /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx

# Si usas dominio propio apuntando al Elastic IP de la EC2:
sudo certbot --nginx -d agrohydro.tudominio.com
```

---

## 8. Respaldos y Operación

- **Respaldo automático diario:** el servicio `agrohydro_backup_cron` ejecuta `pg_dump` cada 24 horas y conserva 30 días en el volumen `backups_data`.
- **Respaldo manual desde la app:** como usuario `ADMIN`, abre **Admin → Respaldos → Ejecutar Respaldo Manual** para guardar snapshots en el bucket `agrohydro-backups` de MinIO.
- **Recomendación AWS:** activa **AWS EBS Snapshots** diarios sobre el volumen de la instancia EC2 para recuperación ante fallos de disco.
