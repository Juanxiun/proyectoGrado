<div align="center">

<img src="Frontend/assets/icon.png" alt="Logo Sistema Académico Shalom" width="110" />

# Sistema de Gestión Académica Shalom

**Plataforma Integral de Gestión Escolar, Analítica Institucional y Aprendizaje Asistido por IA (RAG + LLMs Locales)**

[![.NET 10](https://img.shields.io/badge/ASP.NET_Core-.NET_10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](./Gateway)
[![Deno](https://img.shields.io/badge/Deno-2.9.7-000000?style=for-the-badge&logo=deno&logoColor=white)](./ServiceUser)
[![Expo](https://img.shields.io/badge/Expo_SDK-58.1-000020?style=for-the-badge&logo=expo&logoColor=white)](./Frontend)
[![React Native](https://img.shields.io/badge/React_Native-0.88.1-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](./Frontend)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.12-009688?style=for-the-badge&logo=fastapi&logoColor=white)](./ServiceAcademicLLMs)
[![Ollama](https://img.shields.io/badge/Ollama-Gemma_4_%2B_Mistral-111827?style=for-the-badge&logo=ollama&logoColor=white)](./.Docker/ollama)

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16_Alpine-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](./.Esquems)
[![Redis](https://img.shields.io/badge/Redis-Cache_%2B_Vector_RAG-DC382D?style=for-the-badge&logo=redis&logoColor=white)](./.Docker/main.yml)
[![MinIO](https://img.shields.io/badge/MinIO-S3_Storage-C72E49?style=for-the-badge&logo=minio&logoColor=white)](./.Docker/minio.yml)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./docker-compose.yml)
[![Podman](https://img.shields.io/badge/Podman-Rootless-892CA0?style=for-the-badge&logo=podman&logoColor=white)](./podman-compose.yml)

<p align="center">
  <a href="#1-stack-tecnológico">Stack Tecnológico</a> •
  <a href="#2-requerimientos-de-hardware-y-software">Requerimientos</a> •
  <a href="#3-guía-de-instalación-y-configuración">Instalación Paso a Paso</a> •
  <a href="#4-configuración-del-frontend-móvil-expo">App Móvil (Expo)</a> •
  <a href="#5-credenciales-de-prueba">Usuarios Demo</a> •
  <a href="#6-arquitectura-y-puertos">Arquitectura y Puertos</a> •
  <a href="docx/Manual_Instalacion_y_Configuracion_Shalom.docx">Manual Completo (.docx)</a>
</p>

</div>

---

Plataforma desarrollada como **Proyecto de Grado** para el **Centro Educativo Cristiano Shalom**. Implementa una arquitectura distribuida compuesta por una **aplicación móvil/web multiplataforma (Expo + React Native)**, un **API Gateway centralizado (ASP.NET Core .NET 10 + SignalR)**, **nueve microservicios transaccionales (Deno + Oak)** y un **motor asíncrono de Inteligencia Artificial pedagógica (Python + FastAPI + Ollama)** respaldado por **PostgreSQL 16**, **Redis (Sesiones/PubSub + Vectorial RAG)**, **MinIO S3** y **ClamAV**.

> **Documentación formal descargable:** El manual completo en formato Word se encuentra disponible en [`docx/Manual_Instalacion_y_Configuracion_Shalom.docx`](docx/Manual_Instalacion_y_Configuracion_Shalom.docx).

---

## 1. Stack Tecnológico

### 1.1 Galería Visual de Tecnologías

<div align="center">

| Capa | Tecnologías e Iconos Oficiales | Versiones Clave |
| :---: | :---: | :--- |
| **Frontend Móvil y UI** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="38" title="React Native" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="38" title="TypeScript" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg" width="38" title="Tailwind CSS / NativeWind" /> &nbsp; ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) | **React Native** `0.88.1` · **React** `19.3.0` · **Expo** `~58.1.0` · **TypeScript** `~6.0.3` · **NativeWind** `^4.2.7` · **Skia** `2.14.0` |
| **API Gateway & Tiempo Real** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/csharp/csharp-original.svg" width="38" title="C# 13" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/dotnetcore/dotnetcore-original.svg" width="38" title="ASP.NET Core .NET 10" /> &nbsp; ![SignalR](https://img.shields.io/badge/SignalR_Hub-0078D4?style=flat-square&logo=dotnet&logoColor=white) | **C# 13** · **ASP.NET Core** `.NET 10.0` · **OpenAPI** `10.0.8` · **SignalR WebSockets** (`/hub`) |
| **Microservicios Backend (x9)** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/denojs/denojs-original.svg" width="38" title="Deno Runtime" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="38" title="TypeScript" /> &nbsp; ![JWT](https://img.shields.io/badge/JOSE_JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) | **Deno** `2.9.7` · **Oak** `^17.2.0` · **@db/postgres** `^0.19.5` · **ioredis** `^5.4.1` · **jose** `^5.9.6` · **bcryptjs** · **sharp** · **Brevo 2FA** |
| **Motor IA, LLMs & RAG** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="38" title="Python 3.12" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" width="38" title="FastAPI" /> &nbsp; ![Ollama](https://img.shields.io/badge/Ollama_16K-111827?style=flat-square&logo=ollama&logoColor=white) | **Python** `3.12` · **FastAPI + Uvicorn** · **Ollama** (`gemma4:e4b` → `shalom-gemma`, `mistral:7b` → `shalom-mistral`, `nomic-embed-text`) · **PyMuPDF / python-docx** |
| **Datos, Caché & Objetos** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="38" title="PostgreSQL 16" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" width="38" title="Redis & Redis Stack" /> &nbsp; ![MinIO](https://img.shields.io/badge/MinIO_S3-C72E49?style=flat-square&logo=minio&logoColor=white) &nbsp; ![ClamAV](https://img.shields.io/badge/ClamAV-E02424?style=flat-square&logo=linux&logoColor=white) | **PostgreSQL** `16-alpine` · **pgAdmin 4** `9.17` · **Redis** `7.4-alpine` · **Redis Stack** (RAG) · **Chainguard MinIO** · **ClamAV** (`3310`) |
| **Contenedores & GPU** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="38" title="Docker" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/podman/podman-original.svg" width="38" title="Podman" /> &nbsp; ![NVIDIA](https://img.shields.io/badge/NVIDIA_CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) &nbsp; ![AMD](https://img.shields.io/badge/AMD_ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white) | **Docker Compose** `v2.24+` · **Podman** `5.x` (`podman-compose`) · **NVIDIA Container Toolkit / CDI** · **AMD ROCm / HIP / Vulkan** |
| **Sistemas Soportados** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg" width="38" title="Windows 10/11 WSL 2" /> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="38" title="GNU/Linux" /> | **Windows 10 / 11** (WSL 2) · **GNU/Linux** (Ubuntu, Debian, Fedora, Arch / CachyOS) |

</div>

---

## 2. Requerimientos de Hardware y Software

### 2.1 Especificaciones de Hardware

| Recurso | Mínimo Funcional | Recomendado (Desarrollo + GPU) | Óptimo / Servidor Institucional |
| :--- | :--- | :--- | :--- |
| **CPU** | 6 núcleos / 12 hilos x86_64 AVX2 (Core i5 Gen 10+ o Ryzen 5 4600H+) | **8 núcleos / 16 hilos** (Core i7 Gen 12+ o Ryzen 7 5800H / 7840HS+) | 12–16+ núcleos (AMD EPYC / Ryzen 9 / Intel Xeon) |
| **RAM** | 16 GB DDR4 | **32 GB DDR4 / DDR5** (holgura para contenedores + WSL 2 + ClamAV + IA) | 64 GB DDR5 / ECC |
| **GPU (IA Local)** | Sin GPU dedicada o 6 GB VRAM (modo híbrido CPU+GPU) | **NVIDIA RTX 3060 / 4060+ (8–12 GB VRAM)** o **AMD Radeon RX 6700 XT / 7600 XT+ (8–16 GB VRAM)** | RTX 4080 / 4090 (16–24 GB VRAM) o Radeon RX 7900 XT/XTX |
| **Disco** | 60 GB libres en SSD SATA | **100 GB libres en SSD NVMe PCIe 3.0 / 4.0** | 250+ GB SSD NVMe |
| **Red** | 100 Mbps (descarga inicial de imágenes y modelos ~12 GB) | Wi-Fi 6 / Gigabit Ethernet (red LAN para pruebas móviles con Expo Go) | 1 Gbps / 2.5 Gbps Ethernet con IP fija |

### 2.2 Requerimientos de Software

| Componente | Windows 10 / 11 (64 bits) | GNU/Linux (64 bits) |
| :--- | :--- | :--- |
| **Base del Sistema** | Windows 10 `22H2+` o Windows 11 con **WSL 2** (`wsl --install` / `wsl --update`) | Kernel `6.1+` con `cgroups v2` (Ubuntu 22.04/24.04, Debian 12, Fedora 40+, Arch/CachyOS) |
| **Contenedores** | **Docker Desktop 4.30+** (motor WSL 2) **o** **Podman 5.x** (`podman machine`) | **Docker Engine 24.0+** (`docker compose`) **o** **Podman 4.9+/5.x** + `podman-compose` |
| **Frontend Móvil** | **Node.js 22+ LTS**, `npm`, Android Studio (opcional para emulador AVD) o app **Expo Go** | **Node.js 22+ LTS**, `npm`, Android Studio (opcional) o app **Expo Go** |
| **Drivers GPU** | NVIDIA Game Ready / Studio Driver `550+` **o** AMD Software: Adrenalin Edition `24.x+` | Driver propietario NVIDIA `550+` + `nvidia-container-toolkit` **o** `amdgpu` + **ROCm 6.1+** |
| **Herramientas** | `git`, PowerShell 5.1/7+, `psql` opcional (puede usarse el `psql` del contenedor) | `git`, `curl`, `bash`, `postgresql-client` opcional |

---

## 3. Guía de Instalación y Configuración

### Paso 1: Clonar el repositorio y configurar el `.env` del Backend

Copie la plantilla `.env.container.example` hacia `.env` en la raíz del proyecto:

```bash
# Linux / macOS / Git Bash
cp .env.container.example .env

# Windows PowerShell
Copy-Item .env.container.example .env
```

Verifique los parámetros principales dentro de `.env`:
- **Si usa Docker:** mantenga `DB_HOST=host.docker.internal`, `REDIS_URL=host.docker.internal`, `REDIS_RAG_HOST=host.docker.internal`, `MINIO_ENDPOINT=http://host.docker.internal:9000` y `OLLAMA_BASE_URL=http://host.docker.internal:11434`.
- **Si usa Podman:** cambie cada `host.docker.internal` por **`host.containers.internal`**.
- Asegúrese de definir `DB_NAME=ShalomDB`, `DB_NAME_GAMIFICATION=ShalomDBGM`, `DB_USER=ShalomAccess`, `DB_PASS=ShAloM4`, `REDIS_USER=cache_user`, `REDIS_PASSWORD=UserCachePass123`, `REDIS_RAG_USERNAME=admin`, `REDIS_RAG_PASSWORD=AdminRagPass123` y un `JWT_SECRET` idéntico para todos los servicios.

---

### Paso 2: Configurar la Aceleración por Tarjeta Gráfica (GPU) para Ollama

<details>
<summary><b>Opción A: Tarjeta Gráfica NVIDIA (Windows y Linux) — Configuración por defecto</b></summary>

- **Windows (WSL 2):** Instale únicamente el driver oficial NVIDIA en Windows (`550+`, **nunca** instale `nvidia-driver` de Linux dentro de WSL 2) y compruebe con `nvidia-smi` y `wsl nvidia-smi`. Si usa Podman en Windows, ejecute una vez:
  ```powershell
  podman machine ssh "sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml"
  ```
- **Linux:** Instale el driver propietario NVIDIA y `nvidia-container-toolkit`:
  ```bash
  # Para Docker:
  sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker

  # Para Podman (interfaz CDI usada en .Podman/ollama/llm.yml):
  sudo mkdir -p /etc/cdi && sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
  ```
</details>

<details>
<summary><b>Opción B: Tarjeta Gráfica AMD Radeon (Linux ROCm y Windows Adrenalin)</b></summary>

- **Linux (Docker / Podman con ROCm):** Agregue su usuario a los grupos `render` y `video` (`sudo usermod -aG render,video $USER`). En `.Docker/ollama/llm.yml` (o `.Podman/ollama/llm.yml`), cambie la imagen a `ollama/ollama:rocm`, reemplace el bloque `nvidia` por `devices: ["/dev/kfd:/dev/kfd", "/dev/dri:/dev/dri"]` y `group_add: ["video", "render"]` (`["keep-groups"]` en Podman rootless).
- **Windows (AMD Adrenalin + Ollama Nativo):** Instale **AMD Software: Adrenalin Edition** y **Ollama para Windows** en el host configurando `OLLAMA_HOST=0.0.0.0:11434` y `OLLAMA_CONTEXT_LENGTH=16384`. Descargue `gemma4:e4b`, `mistral:7b` y `nomic-embed-text` y omita levantar `llm.yml` en contenedor (`service-llms` consumirá la GPU Radeon directamente por el puerto `11434` del host).
</details>

---

### Paso 3: Inicializar Infraestructura de Datos y Cargar PostgreSQL

Levante primero la pila de datos (`PostgreSQL 16`, `pgAdmin`, `Redis Cache 6379`, `Redis RAG 6380` y `RedisInsight`):

```bash
# Con Docker:
docker compose -f .Docker/main.yml -p shalom_infra up -d

# O con Podman:
podman-compose -f .Podman/main.yml up -d
```

Cree el rol `ShalomAccess`, las bases `ShalomDB` / `ShalomDBGM` y cargue los esquemas y semillas de `.Esquems/` (en Podman reemplace `docker` por `podman`):

```powershell
# 1. Crear rol operativo, bases de datos y extensión pgcrypto
docker exec -i postgresdb psql -U Juanxiu -d postgres -c "CREATE USER \"ShalomAccess\" WITH PASSWORD 'ShAloM4';"
docker exec -i postgresdb psql -U Juanxiu -d postgres -c "CREATE DATABASE \"ShalomDB\" OWNER \"ShalomAccess\";"
docker exec -i postgresdb psql -U Juanxiu -d postgres -c "CREATE DATABASE \"ShalomDBGM\" OWNER \"ShalomAccess\";"
docker exec -i postgresdb psql -U Juanxiu -d postgres -c "CREATE DATABASE \"TorneoCB\" OWNER \"Juanxiu\";"
docker exec -i postgresdb psql -U Juanxiu -d ShalomDB -c "CREATE EXTENSION IF NOT EXISTS pgcrypto; GRANT ALL ON SCHEMA public TO \"ShalomAccess\";"
docker exec -i postgresdb psql -U Juanxiu -d ShalomDBGM -c "CREATE EXTENSION IF NOT EXISTS pgcrypto; GRANT ALL ON SCHEMA public TO \"ShalomAccess\";"

# 2. Cargar esquemas (BDmain.sql, BDgm.sql) y datos de demostración (datos.sql) — Windows PowerShell:
Get-Content -Raw .Esquems\BDmain.sql | docker exec -i postgresdb psql -U Juanxiu -d ShalomDB -v ON_ERROR_STOP=1
Get-Content -Raw .Esquems\BDgm.sql   | docker exec -i postgresdb psql -U Juanxiu -d ShalomDBGM -v ON_ERROR_STOP=1
Get-Content -Raw .Esquems\datos.sql  | docker exec -i postgresdb psql -U Juanxiu -d ShalomDB -v ON_ERROR_STOP=1

# (En Linux reemplazar las 3 líneas anteriores por redirección '< .Esquems/archivo.sql')

# 3. Otorgar privilegios sobre tablas y secuencias a ShalomAccess
docker exec -i postgresdb psql -U Juanxiu -d ShalomDB -c "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO \"ShalomAccess\"; GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO \"ShalomAccess\";"
docker exec -i postgresdb psql -U Juanxiu -d ShalomDBGM -c "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO \"ShalomAccess\"; GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO \"ShalomAccess\";"
```

---

### Paso 4: Orden Estricto de Arranque de Contenedores (Ollama -> Backend -> MinIO)

> **REGLA CRÍTICA DE RED (`shalom_backend`):** **NUNCA arranque `minio.yml` antes que el Backend (`docker-compose.yml` / `podman-compose.yml`).**  
> El archivo `.Docker/minio.yml` declara la red `shalom_backend` como `external: true` para compartir resolución DNS con `shalom_antivirus` (`3310`). Dicha red es creada por el proyecto principal del Backend; iniciar MinIO antes provocará fallo de red inexistente en Docker o conflicto de propiedad de red en Podman.

```bash
# ── OPCIÓN DOCKER ──────────────────────────────────────────────────────────────
# 1. Motor IA Ollama + calibración automática de shalom-gemma y shalom-mistral
docker compose -f .Docker/ollama/llm.yml -p shalom_ollama up -d

# 2. Backend Principal + API Gateway (CREA la red shalom_backend)
docker compose -p shalom_backend --env-file .env up -d --build

# 3. Almacenamiento MinIO + ClamAV (SE UNE a shalom_backend, siempre DESPUÉS del Backend)
docker compose -f .Docker/minio.yml -p shalom_storage up -d
```

```bash
# ── OPCIÓN PODMAN ──────────────────────────────────────────────────────────────
podman-compose -f .Podman/ollama/llm.yml up -d
podman-compose -f podman-compose.yml -p shalom_backend --env-file .env up -d --build
podman-compose -f .Podman/minio.yml up -d
```

#### Comprobación rápida del API Gateway

```bash
curl -s http://localhost:5141/health
# Respuesta esperada: {"status":"ok","service":"RestApi","timestamp":"...","version":"1.2.0"}
```

---

## 4. Configuración del Frontend Móvil (Expo)

El cliente móvil vive en [`Frontend/`](./Frontend) y se ejecuta directamente en el host (no contenerizado). Configure `Frontend/.env` según dónde abrirá la aplicación:

| Modo de Ejecución | `EXPO_PUBLIC_API_URL` | `EXPO_PUBLIC_MEDIA_URL` | Comando de Inicio |
| :--- | :--- | :--- | :--- |
| **Emulador Android Studio (AVD)** | `http://10.0.2.2:5141` | `http://10.0.2.2:9000` | `npx expo start -c --android` |
| **Celular Físico en Wi-Fi / LAN** | `http://<IP_LOCAL_PC>:5141` | `http://<IP_LOCAL_PC>:9000` | `npx expo start --lan -c` |
| **Navegador Web Local** | `http://localhost:5141` | `http://localhost:9000` | `npx expo start -c --web` |

```bash
# Instalar dependencias e iniciar Expo (siempre usar -c al cambiar Frontend/.env)
cd Frontend
npm install

# Para Emulador Android Studio (tras configurar 10.0.2.2 en Frontend/.env):
npx expo start -c --android

# Para Dispositivo Físico con Expo Go en la misma red Wi-Fi (consultar IP con ipconfig / ip -4 addr):
npx expo start --lan -c
```

> Si conecta un teléfono físico por Wi-Fi/LAN, asegúrese de permitir tráfico entrante TCP en los puertos **`5141`**, **`9000`** y **`8081`** en el firewall de su PC o Laptop.

---

## 5. Credenciales de Prueba

Al cargar [`.Esquems/datos.sql`](.Esquems/datos.sql), se habilitan **400 estudiantes**, **16 docentes**, **6 administrativos** y **2 directores** para la **Gestión 2026** (con horarios, mensualidades, tareas, notas y asistencia en 1° de Secundaria A y B). Todas las cuentas de prueba usan la contraseña **`Shalom2026#`**:

| Rol y Curso Asignado | Nombre Completo | Usuario | Correo Institucional | Contraseña |
| :--- | :--- | :--- | :--- | :--- |
| **Director Institucional** | Carla Alarcón Shalom | `director12026` | `director12026@shalom.edu.bo` | `Shalom2026#` |
| **Director Institucional (2)** | Miguel Beltrán Shalom | `director22026` | `director22026@shalom.edu.bo` | `Shalom2026#` |
| **Maestro de Matemática — 1° Sec. A** *(Asesor)* | Carla Alarcón Docente | `docente012026` | `docente012026@shalom.edu.bo` | `Shalom2026#` |
| **Maestro de Matemática — 1° Sec. B** *(Asesor)* | Miguel Beltrán Docente | `docente022026` | `docente022026@shalom.edu.bo` | `Shalom2026#` |
| **Estudiante — 1° Secundaria A** *(CI 5000218)* | Tomás Romero Quispe | `roquto50185` | `roquto50185@shalom.edu.bo` | `Shalom2026#` |
| **Estudiante — 1° Secundaria A** *(CI 5000219)* | Isabel Rojas Díaz | `rodiis50196` | `rodiis50196@shalom.edu.bo` | `Shalom2026#` |
| **Estudiante — 1° Secundaria B** *(CI 5000201)* | Ana Suárez Flores | `suflan50016` | `suflan50016@shalom.edu.bo` | `Shalom2026#` |

> **Nota sobre 2FA:** Los **estudiantes** inician sesión de forma directa. Los roles **director** y **profesor** requieren código 2FA; en entorno local sin correo saliente puede leer el código emitido con `docker logs --tail 25 shalom_service_user`.

---

## 6. Arquitectura y Puertos

### 6.1 Topología de Microservicios

```text
+─────────────────────────────────────────────────────────────────+
|                      CLIENTE (Mobile / Web)                     |
|           Expo + React Native + TypeScript + NativeWind         |
|                   (Puerto 8081 / Metro Bundler)                 |
+─────────────────────────────────────────────────────────────────+
                                │
                                │ REST /api/*  +  WS SignalR /hub
                                v
+─────────────────────────────────────────────────────────────────+
|                     API GATEWAY (Gateway/)                      |
|             ASP.NET Core .NET 10 (Puertos 5141 / 7064)          |
|         Reverse Proxy -> 9 Servicios Deno  +  SignalR Hub       |
+─────────────────────────────────────────────────────────────────+
                                │
      +───────────+───────────+─┴─────────+───────────+───────────+
      v           v           v           v           v           v
+───────────+ +───────────+ +───────────+ +───────────+ +───────────+
|   User    | | Academic  | |Enrollment | | Homework  | |Notificat. |
|   8880    | |   8881    | |   8882    | |   8883    | |   8884    |
+───────────+ +───────────+ +───────────+ +───────────+ +───────────+
      │           │           │           │           │
      v           v           v           v           │
+───────────+ +───────────+ +───────────+ +───────────+ │
|  Billing  | | Dashboard | |Gamificat. | |ControlAc. | │
|   8886    | |   8885    | |   8887    | |   8888    | │
+───────────+ +───────────+ +───────────+ +───────────+ │
      │           │           │           │           │
      +───────────+───────────+─────┬─────+───────────+
                                    v
+─────────────────────────────────────────────────────────────────+
|                 SERVICIO LLM (ServiceAcademicLLMs)              |
|               Python 3.12 + FastAPI + Ollama (8890)             |
+─────────────────────────────────────────────────────────────────+
                                    │
              +─────────────────────┼─────────────────────+
              v                     v                     v
     PostgreSQL (5432)     Redis (6379 / 6380)     MinIO (9000/9001)
   ShalomDB / ShalomDBGM    Sesiones + Vector       Buckets S3 +
                              Database RAG          ClamAV (3310)
```

### 6.2 Tablero Maestro de Puertos

| Contenedor / Servicio | Puerto Host | Protocolo / Propósito |
| :--- | :--- | :--- |
| `shalom_api_gateway` | **TCP 5141 / 7064** | Punto único de entrada REST (`/api/**`), SignalR (`/hub`) y `/health`. |
| `shalom_service_user` | TCP 8880 | Autenticación, 2FA, sesiones únicas, RBAC y usuarios (`/ws`). |
| `shalom_service_academic` | TCP 8881 | Periodos, trimestres, aulas, materias, malla curricular y horarios. |
| `shalom_service_enrollment` | TCP 8882 | Solicitudes de admisión, inscripciones y asesores de curso. |
| `shalom_service_homework` | TCP 8883 | Materiales, encargos, entregas, calificaciones y evaluaciones IA. |
| `shalom_service_notification` | TCP 8884 | Reglas de eventos Redis Pub/Sub y bandeja de notificaciones. |
| `shalom_service_dashboard` | TCP 8885 | KPIs directivos, reportes consolidados y alertas tempranas. |
| `shalom_service_billing` | TCP 8886 | Planes de pago, emisión de pensiones, cobros y control de mora. |
| `shalom_service_gamification` | TCP 8887 | Rachas diarias, puntos individuales/globales, insignias y tienda. |
| `shalom_service_control_academico` | TCP 8888 | Cuaderno docente, control de asistencia y seguimiento escolar. |
| `shalom_service_llms` | TCP 8890 (`127.0.0.1`) | Pipelines RAG, resúmenes pedagógicos y generación de cuestionarios. |
| `postgresdb` / `pgadmin` | TCP 5432 / **30001** | Motor PostgreSQL 16 (`ShalomDB`, `ShalomDBGM`) y consola web pgAdmin 4. |
| `rediscacheserver` / `redisragserver` | TCP 6379 / 6380 | Redis 7.4 (Sesiones/PubSub) y Redis Stack (Índice vectorial RAG). |
| `redisinsightpanel` | **TCP 8002** | Panel visual RedisInsight. |
| `miniostorage` / `shalom_antivirus` | **TCP 9000 / 9001** / 3310 | API S3 (`9000`), Consola MinIO (`9001`) y escaneo ClamAV (`3310`). |
| `shalom_ollama` | TCP 11434 | Servidor local de inferencia LLM (`shalom-gemma`, `shalom-mistral`). |
| `Frontend` (Expo Metro) | **TCP 8081** | Servidor de desarrollo móvil React Native / Expo. |

---

## 7. Modelo de Datos Relacional y Módulos

El modelo se divide en dos bases de datos independientes: `ShalomDB` para la operación académica-financiera y `ShalomDBGM` para gamificación estudiantil.

### 7.1 Diagrama Entidad-Relación (`ShalomDB`)

```mermaid
erDiagram
    roles ||--o{ usuarios : "asigna"
    usuarios ||--|| usuario_cuenta : "posee"
    usuarios ||--|| usuario_documentos : "registra"
    usuarios ||--|| usuario_direcciones : "asocia"
    usuarios ||--o{ usuario_contactos : "contiene"
    usuarios ||--|| estudiantes : "perfil"
    usuarios ||--|| apoderados : "perfil"
    usuarios ||--|| maestros : "perfil"
    estudiantes ||--o{ estudiante_apoderado : "vincula"
    apoderados ||--o{ estudiante_apoderado : "vincula"
    maestros ||--o{ maestro_materias : "asigna"
    materias ||--o{ maestro_materias : "pertenece"
    periodos_academicos ||--o{ trimestres : "divide"
    periodos_academicos ||--o{ cursos_periodo : "habilita"
    periodos_academicos ||--o{ planes_pago : "aplica"
    periodos_academicos ||--o{ mallas_curriculares : "rige"
    periodos_academicos ||--o{ pensiones : "factura"
    cursos ||--o{ cursos_periodo : "instancia"
    turnos ||--o{ cursos_periodo : "asigna"
    turnos ||--o{ horarios : "establece"
    cursos_periodo ||--o{ horarios : "estructura"
    cursos_periodo ||--o{ asignaciones_docentes : "imparte"
    cursos_periodo ||--o{ inscripciones : "matricula"
    materias ||--o{ grado_materias : "agrega"
    materias ||--o{ malla_temas : "desglosa"
    materias ||--o{ asignaciones_docentes : "dicta"
    asignaciones_docentes ||--o{ horarios : "programa"
    asignaciones_docentes ||--o{ materia_materiales : "publica"
    asignaciones_docentes ||--o{ encargos : "asigna"
    asignaciones_docentes ||--o{ asistencia : "evalúa"
    encargos ||--o{ encargo_entregas : "recibe"
    encargos ||--o{ calificaciones : "registra"
    estudiantes ||--o{ encargo_entregas : "envía"
    estudiantes ||--o{ calificaciones : "obtiene"
    estudiantes ||--o{ asistencia : "computa"
    estudiantes ||--o{ inscripciones : "cursa"
    estudiantes ||--o{ pensiones : "adeuda"
    estudiantes ||--o{ pagos : "abona"
    planes_pago ||--o{ cuotas_plan_pago : "desglosa"
    planes_pago ||--o{ pensiones : "regula"
    pensiones ||--o{ pago_pensiones : "amortiza"
    pagos ||--o{ pago_pensiones : "liquida"
```

### 7.2 Distribución de Tablas por Microservicio

| Módulo Backend | Tablas Principales | Responsabilidad Operativa |
| :--- | :--- | :--- |
| **ServiceUser** | `roles`, `usuarios`, `usuario_cuenta`, `usuario_documentos`, `usuario_direcciones`, `usuario_contactos`, `estudiantes`, `apoderados`, `maestros` | Autenticación, perfiles, 2FA, RBAC y sesiones únicas. |
| **ServiceAcademic** | `periodos_academicos`, `trimestres`, `turnos`, `aulas`, `materias`, `cursos`, `grado_materias`, `malla_temas`, `cursos_periodo`, `mallas_curriculares`, `asignaciones_docentes`, `horarios` | Estructura escolar, horarios automáticos y mallas de estudio. |
| **ServiceEnrollment** | `solicitudes_inscripcion`, `inscripciones`, `curso_asesor` | Matriculación y asignación de asesores por paralelo. |
| **ServiceHomework** | `materia_materiales`, `encargos`, `encargo_materiales`, `encargo_entregas`, `calificaciones`, `evaluaciones_trimestrales` | Recursos didácticos, entregas, notas y aprendizaje inteligente. |
| **ServiceControlAcademic** | `asistencia`, `examenes`, `reportes_academicos` | Control diario de asistencia y seguimiento cualitativo docente. |
| **ServiceBilling** | `planes_pago`, `cuotas_plan_pago`, `pensiones`, `pagos`, `pago_pensiones` | Cartera estudiantil, cuotas mensuales y recibos de pago. |
| **ServiceGamification** | `estudiantes_gamificacion`, `rachas_diarias`, `puntos_individuales`, `puntos_globales`, `insignias`, `trofeos`, `tienda_recompensas` | Motor de incentivos, rachas de estudio y tienda de recompensas. |

---

## 8. Impacto Operativo y Estructura del Repositorio

### 8.1 Optimización de Tiempos Institucionales

| Flujo Académico / Administrativo | Proceso Manual Previo | Sistema Shalom | Reducción |
| :--- | :---: | :---: | :---: |
| **Inscripción de Estudiante** | 45 min | 5 min | **88.8 %** |
| **Control de Asistencia por Aula** | 30 min | 3 min | **90.0 %** |
| **Entrega y Verificación de Tareas** | 15 min | 2 min | **86.6 %** |
| **Cierre de Trimestre y Promedios** | 60 min | 10 min | **83.3 %** |
| **Generación de Plan de Colegiaturas** | 120 min | 5 min | **95.8 %** |
| **Consolidación de Indicadores (KPIs)** | 240 min | 2 min | **99.1 %** |

### 8.2 Estructura de Directorios

```text
proyectoGrado/
├── README.md                         # Documentación principal del repositorio
├── docker-compose.yml                # Orquestación principal en Docker (red shalom_backend)
├── podman-compose.yml                # Orquestación principal en Podman (rootless / Containerfile)
├── .env.container.example            # Plantilla de variables de entorno del backend
├── .Docker/                          # Manifiestos de infraestructura para Docker
│   ├── main.yml                      # PostgreSQL 16, pgAdmin 4, Redis Cache/RAG y RedisInsight
│   ├── minio.yml                     # MinIO S3 y Antivirus ClamAV (iniciar después del Backend)
│   └── ollama/                       # Servidor Ollama + init-models.sh + skills pedagógicos
├── .Podman/                          # Manifiestos equivalentes adaptados para Podman + CDI
├── .Esquems/                         # Scripts SQL relacionales y semillas
│   ├── BDmain.sql                    # Esquema principal (ShalomDB)
│   ├── BDgm.sql                      # Esquema y semillas de gamificación (ShalomDBGM)
│   ├── datos.sql                     # Lote de demostración Gestión 2026 (clave: Shalom2026#)
│   └── Clear/                        # Limpieza transaccional segura de bases de prueba
├── docx/                             # Documentación formal en formato Word (.docx)
├── Frontend/                         # Aplicación móvil/web en React Native + Expo SDK 58
├── Gateway/                          # API Gateway central en ASP.NET Core (.NET 10) + SignalR
├── ServiceUser/                      # Microservicio de usuarios, sesiones y 2FA (Deno)
├── ServiceAcademic/                  # Microservicio de gestión académica y horarios (Deno)
├── ServiceEnrollment/                # Microservicio de inscripciones y asesores (Deno)
├── ServiceHomework/                  # Microservicio de materiales, tareas y notas (Deno)
├── ServiceNotification/              # Microservicio de notificaciones y Pub/Sub (Deno)
├── ServiceDashboard/                 # Microservicio de analítica directiva (Deno)
├── ServiceBilling/                   # Microservicio de pensiones y cobranza (Deno)
├── ServiceGamification/              # Microservicio de gamificación estudiantil (Deno)
├── ServiceControlAcademic/           # Microservicio de asistencia y control escolar (Deno)
└── ServiceAcademicLLMs/              # Servicio de IA, embeddings y RAG (Python + FastAPI)
```
