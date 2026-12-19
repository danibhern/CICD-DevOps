# CI/CD DevOps · Tienda Perritos

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-ECR%20%2B%20EC2%20%2B%20SSM-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Contenedores-2496ED?style=flat&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat&logo=mysql&logoColor=white)

Laboratorio de **CI/CD con GitHub Actions** para una tienda de alimentos para
perros ("Tienda Perritos"): aplicación full-stack (frontend estático + API
Node/Express + base de datos MySQL) con despliegue automático en AWS
(**ECR → EC2 vía SSM**).

---

## 🏗️ Arquitectura

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  FRONTEND        │     │  BACKEND         │     │  DB (MySQL)      │
│  Nginx estático  │ ──▶ │  Express + mysql2 │ ──▶ │  tienda_perritos │
│  (index.html)    │     │  puerto 3001      │     │  puerto 3306     │
└──────────────────┘     └──────────────────┘     └──────────────────┘
        │                         │
        ▼                         ▼
┌──────────────────────────────────────────────────┐
│        GitHub Actions (CI/CD por componente)     │
│  checkout → docker build → push ECR → SSM → EC2  │
└──────────────────────────────────────────────────┘
```

Cada componente (backend, frontend, db) tiene su propio workflow que se
dispara por cambios en su carpeta y publica la imagen en **Amazon ECR**, luego
despliega en instancias **EC2** mediante **SSM** (sin abrir puertos SSH).

---

## 📁 Estructura

```
CICD-DevOps/
├── .github/
│   └── workflows/
│       ├── cicd-tienda-backend.yml   # Backend → ECR → SSM
│       ├── cicd-tienda-frontend.yml  # Frontend → ECR → SSM
│       └── cicd-tienda-db.yml        # DB → ECR → SSM
├── backend/
│   ├── server.js          # API Express (CRUD productos)
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── index.html         # Cliente estático
│   ├── app.js
│   ├── default.conf       # Config de Nginx
│   └── Dockerfile
├── db/
│   ├── init.sql           # Esquema + datos semilla
│   └── Dockerfile
└── README.md
```

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Node.js · Express · mysql2 · CORS |
| Frontend | HTML + Nginx |
| Base de datos | MySQL 8 |
| CI/CD | GitHub Actions |
| Despliegue | Docker · Amazon ECR · Amazon EC2 · AWS SSM |

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS ECR](https://img.shields.io/badge/AWS_ECR-registry-FF9900?style=flat&logo=amazonaws&logoColor=white)

---

## 🚀 Instalación y ejecución

### Local (sin AWS)

```bash
# Backend
cd backend
npm install
npm start          # http://localhost:3001

# Frontend (en otra terminal)
cd frontend
# sirve index.html con cualquier servidor estático, p. ej.:
python3 -m http.server 8080
```

### Con Docker (local)

```bash
docker build -t tienda-backend ./backend
docker run -p 3001:3001 -e DB_HOST=<host> tienda-backend
```

---

## ⚙️ Despliegue CI/CD

Los workflows de `.github/workflows/` automatizan:

1. **Checkout** del código.
2. **Configuración de credenciales AWS** (`AWS_ACCESS_KEY_ID`,
   `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION`).
3. **Login en Amazon ECR** (`aws-actions/amazon-ecr-login@v1`).
4. **Build y push** de la imagen al repositorio ECR del componente.
5. **Despliegue en EC2** vía `aws ssm send-command` (documento
   `AWS-RunShellScript`): hace pull de la imagen y reinicia el contenedor.

### Secretos requeridos en GitHub

| Secreto | Descripción |
|---|---|
| `AWS_ACCESS_KEY_ID` | Credencial de acceso |
| `AWS_SECRET_ACCESS_KEY` | Credencial secreta |
| `AWS_SESSION_TOKEN` | Token de sesión (si aplica) |
| `AWS_REGION` | Región de los recursos |
| `ECR_REGISTRY` | Registro ECR |
| `ECR_REPO_URL_BACKEND` | URL del repositorio ECR del backend |
| `EC2_BACKEND_INSTANCE_ID` | ID de la instancia EC2 destino |

> ⚠️ **Seguridad:** el `server.js` contiene credenciales de BD por defecto
> (`root` / `admin123`) pensadas solo para el laboratorio. En producción deben
> usarse variables de entorno o AWS Secrets Manager y nunca subirse al repo.

---

## 📡 API (backend)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/productos` | Listar productos |
| GET | `/api/productos/:id` | Producto por ID |
| POST | `/api/productos` | Crear producto |
| PUT | `/api/productos/:id` | Actualizar producto |
| DELETE | `/api/productos/:id` | Eliminar producto |
| GET | `/api/health` | Estado del servicio |

---

## 📄 Licencia

MIT — ver archivo [LICENSE](LICENSE) si se agrega.