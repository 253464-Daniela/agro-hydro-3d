# Guía de Despliegue Multi-Instancia en AWS EC2 (Sin Docker y Sin Swap)

Esta guía detalla paso a paso cómo desplegar **AgroHydro 3D** de forma nativa (sin Docker y sin Swap) repartido en **3 instancias AWS EC2 `t3.micro` (1 GB RAM c/u)** dentro de la misma VPC con **Ubuntu Server 24.04 LTS**.

---

## 1. Crear VPC, Subred, Security Groups y las 3 Instancias EC2

### 1.1 Crear la VPC (Consola de AWS → **VPC**)
1. Entra a **VPC → Your VPCs → Create VPC**.
2. Selecciona **VPC and more** (el asistente crea automáticamente la subred, el *Internet Gateway* y la tabla de rutas):
   - **Name tag auto-generation:** `agrohydro`
   - **IPv4 CIDR block:** `10.0.0.0/16`
   - **Number of Availability Zones (AZs):** `1` *(mantiene las 3 instancias en la misma zona para evitar latencia y cargos entre AZs)*.
   - **Number of public subnets:** `1` (`10.0.1.0/24`).
   - **Number of private subnets:** `0` *(importante: no uses NAT Gateway porque cuesta ~$32 USD/mes; las 3 instancias van en la subred pública para poder instalar paquetes con `apt`, pero aisladas por Security Group)*.
   - **NAT gateways:** `None`
   - **VPC endpoints:** `None`
3. Haz clic en **Create VPC**.
4. Ve a **VPC → Subnets**, selecciona la subred `agrohydro-subnet-public1-...`, haz clic en **Actions → Edit subnet settings** y marca **Enable auto-assign public IPv4 address** → **Save**.
5. Verifica en la pestaña **Route table** de esa subred que exista la ruta `0.0.0.0/0` apuntando al `igw-...` (*Internet Gateway*).

### 1.2 Crear los 3 Security Groups (Consola de AWS → **EC2 → Security Groups**)
Crea primero `SG-WEB`, luego `SG-API` y finalmente `SG-DB` (todos dentro de la VPC `agrohydro-vpc`):

1. **`SG-WEB` (para EC2 #3 — Frontend/Nginx):**
   - Inbound `HTTP` (`80`): Source `0.0.0.0/0`
   - Inbound `HTTPS` (`443`): Source `0.0.0.0/0`
   - Inbound `SSH` (`22`): Source `My IP`
2. **`SG-API` (para EC2 #2 — Backend/Worker):**
   - Inbound `Custom TCP` (`8000`): Source `SG-WEB` *(selecciona el Security Group `SG-WEB`)*
   - Inbound `SSH` (`22`): Source `My IP`
3. **`SG-DB` (para EC2 #1 — PostgreSQL/Redis/MinIO):**
   - Inbound `PostgreSQL` (`5432`): Source `SG-API`
   - Inbound `Custom TCP` (`6379`): Source `SG-API` *(Redis)*
   - Inbound `Custom TCP` (`9000`): Source `SG-API` *(MinIO)*
   - Inbound `SSH` (`22`): Source `My IP`

### 1.3 Lanzar las 3 Instancias `t3.micro` (Consola de AWS → **EC2 → Launch instance**)
1. Crea un par de llaves (**Key pair**, formato `.pem` si usas SSH/OpenSSH o `.ppk` si usas PuTTY) y descárgalo (ej. `agrohydro-key.pem`).
2. Lanza **3 instancias** con estos valores:
   - **Nombre:** `agrohydro-db` (EC2 #1), `agrohydro-api` (EC2 #2), `agrohydro-web` (EC2 #3).
   - **AMI:** `Ubuntu Server 24.04 LTS (HVM)`.
   - **Instance type:** `t3.micro` (1 GB RAM, 2 vCPU).
   - **Network settings (Edit):**
     - **VPC:** `agrohydro-vpc`
     - **Subnet:** `agrohydro-subnet-public1-...`
     - **Auto-assign public IP:** `Enable`
     - **Firewall (Security groups):** selecciona `SG-DB` para #1, `SG-API` para #2 y `SG-WEB` para #3.
   - **Configure storage:** `10 GB gp3` en cada una (`30 GB` en total, dentro del límite gratuito de EBS).
3. Al iniciar las 3 instancias, anota sus **IPs privadas** (en esta guía usamos como ejemplo):
   - **EC2 #1 (`agrohydro-db`):** `10.0.1.10` — PostgreSQL 16 + PostGIS, Redis, MinIO (~450–650 MB RAM).
   - **EC2 #2 (`agrohydro-api`):** `10.0.1.20` — FastAPI (`uvicorn`) + Celery Worker (`--concurrency=1`) (~350–550 MB RAM).
   - **EC2 #3 (`agrohydro-web`):** `10.0.1.30` — Nginx + Next.js (`npm run start`) (~180–250 MB RAM). Anota también su **Public IPv4 address** para abrir la app en el navegador.

> **Nota Free Tier:** AWS ofrece 750 h/mes gratuitas de `t3.micro` en total. Para proyecto escolar, apaga las 3 instancias cuando no las estés usando o presentando.

---

## 2. Configurar EC2 #1 — Datos (`10.0.1.10`)

Conéctate por SSH a **EC2 #1**:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y postgresql postgresql-16-postgis-3 redis-server wget
```

### 2.1 PostgreSQL + PostGIS
```bash
sudo -u postgres psql -c "CREATE USER agrohydro WITH PASSWORD 'CAMBIA_CLAVE_PG';"
sudo -u postgres psql -c "CREATE DATABASE agrohydro_db OWNER agrohydro;"
sudo -u postgres psql -d agrohydro_db -c "CREATE EXTENSION IF NOT EXISTS postgis;"
```

Habilita conexiones desde la VPC:

```bash
sudo sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/" /etc/postgresql/16/main/postgresql.conf
echo "host agrohydro_db agrohydro 10.0.0.0/16 scram-sha-256" | sudo tee -a /etc/postgresql/16/main/pg_hba.conf
sudo systemctl enable --now postgresql
sudo systemctl restart postgresql
```

### 2.2 Redis
```bash
sudo sed -i "s/^bind .*/bind 127.0.0.1 10.0.1.10/" /etc/redis/redis.conf
sudo systemctl enable --now redis-server
sudo systemctl restart redis-server
```

### 2.3 MinIO (Almacenamiento S3 nativo)
```bash
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
sudo mv minio /usr/local/bin/
sudo mkdir -p /var/lib/minio-data
sudo chown -R ubuntu:ubuntu /var/lib/minio-data
```

Crea `/etc/systemd/system/agrohydro-minio.service`:

```ini
[Unit]
Description=MinIO Object Storage
After=network.target

[Service]
User=ubuntu
Environment="MINIO_ROOT_USER=agrohydro_minio"
Environment="MINIO_ROOT_PASSWORD=CAMBIA_CLAVE_MINIO"
ExecStart=/usr/local/bin/minio server /var/lib/minio-data --address 0.0.0.0:9000 --console-address 127.0.0.1:9001
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now agrohydro-minio
```

---

## 3. Configurar EC2 #2 — Backend y Worker (`10.0.1.20`)

Conéctate por SSH a **EC2 #2**:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git build-essential python3-venv python3-dev \
  libpq-dev gdal-bin libgdal-dev libproj-dev libgeos-dev
```

### 3.1 Clonar repositorio y configurar `backend/.env`
```bash
cd /home/ubuntu
git clone --recurse-submodules https://github.com/253464-Daniela/agro-hydro-3d.git
cd agro-hydro-3d
cp .env.example backend/.env
nano backend/.env
```

Apunta todas las conexiones a la IP privada de **EC2 #1** (`10.0.1.10`) y el CORS a la IP/dominio público de **EC2 #3**:

```env
POSTGRES_HOST=10.0.1.10
DATABASE_URL=postgresql+asyncpg://agrohydro:CAMBIA_CLAVE_PG@10.0.1.10:5432/agrohydro_db
DATABASE_URL_SYNC=postgresql+psycopg://agrohydro:CAMBIA_CLAVE_PG@10.0.1.10:5432/agrohydro_db
REDIS_URL=redis://10.0.1.10:6379/0
MINIO_ENDPOINT=http://10.0.1.10:9000
MINIO_ROOT_USER=agrohydro_minio
MINIO_ROOT_PASSWORD=CAMBIA_CLAVE_MINIO
TITILER_ENDPOINT=http://127.0.0.1:8081
JWT_SECRET_KEY=REEMPLAZA_CON_CLAVE_LARGA_ALEATORIA_MIN_32_CHARS
CORS_ORIGINS=["http://IP_PUBLICA_EC2_3"]
```

### 3.2 Instalar entorno Python, migrar BD y crear usuario Admin
```bash
cd /home/ubuntu/agro-hydro-3d/backend
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e .

alembic upgrade head
python -m src.scripts.seed_admin
```

### 3.3 Servicios `systemd` (`agrohydro-api` y `agrohydro-worker`)
Crea `/etc/systemd/system/agrohydro-api.service`:

```ini
[Unit]
Description=AgroHydro 3D FastAPI
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/agro-hydro-3d/backend
EnvironmentFile=/home/ubuntu/agro-hydro-3d/backend/.env
ExecStart=/home/ubuntu/agro-hydro-3d/backend/.venv/bin/uvicorn src.main:app --host 0.0.0.0 --port 8000
Restart=always

[Install]
WantedBy=multi-user.target
```

Crea `/etc/systemd/system/agrohydro-worker.service`:

```ini
[Unit]
Description=AgroHydro 3D Celery Worker
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/agro-hydro-3d/backend
EnvironmentFile=/home/ubuntu/agro-hydro-3d/backend/.env
ExecStart=/home/ubuntu/agro-hydro-3d/backend/.venv/bin/celery -A src.core.celery_app worker --loglevel=info --concurrency=1
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now agrohydro-api agrohydro-worker
```

---

## 4. Configurar EC2 #3 — Frontend y Nginx (`10.0.1.30`)

Conéctate por SSH a **EC2 #3** e instala Node.js 20 y Nginx:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl nginx
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

cd /home/ubuntu
git clone --recurse-submodules https://github.com/253464-Daniela/agro-hydro-3d.git
```

### 4.1 Compilar Frontend en tu PC local (para evitar picos >1 GB RAM en `t3.micro`)
En tu computadora local, dentro de la carpeta `frontend/`:

```bash
# Linux/macOS/Git Bash (en PowerShell usa $env:NEXT_PUBLIC_API_URL="...")
NEXT_PUBLIC_API_URL="http://IP_PUBLICA_EC2_3/api/v1" npm run build
scp -i tu-llave.pem -r .next ubuntu@IP_PUBLICA_EC2_3:/home/ubuntu/agro-hydro-3d/frontend/
```

De vuelta en **EC2 #3**, instala solo dependencias de producción y crea el servicio:

```bash
cd /home/ubuntu/agro-hydro-3d/frontend
npm ci --omit=dev
```

Crea `/etc/systemd/system/agrohydro-front.service`:

```ini
[Unit]
Description=AgroHydro 3D Frontend Next.js
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/agro-hydro-3d/frontend
ExecStart=/usr/bin/npm run start -- -H 127.0.0.1 -p 3000
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now agrohydro-front
```

### 4.2 Configurar Nginx hacia EC2 #2 (`10.0.1.20`) y Frontend local
Crea `/etc/nginx/sites-available/agrohydro`:

```nginx
server {
    listen 80;
    server_name _;
    client_max_body_size 150M;

    # Proxy al Backend en EC2 #2
    location /api/ {
        proxy_pass http://10.0.1.20:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    # Proxy al Frontend local en EC2 #3
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/agrohydro /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

---

## 5. Verificación Final

1. Abre `http://IP_PUBLICA_EC2_3` en el navegador.
2. Verifica la salud de la API en `http://IP_PUBLICA_EC2_3/api/v1` o `http://IP_PUBLICA_EC2_3/docs` (si expones `/docs` en Nginx).
3. Inicia sesión con `admin@agrohydro.org` / `AdminAgro2026!` y cambia la contraseña desde **Clave**.
