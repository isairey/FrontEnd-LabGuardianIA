# LabGuardian AI — Frontend

\<p align="center">
&#x20; \<img src="public/logo.png" alt="LabGuardian AI" width="220" />
\</p>

\<p align="center">   Plataforma web de LabGuardian AI para la visualización y gestión de información mediante una interfaz moderna, conectada a una API desarrollada con FastAPI. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" alt="React 19" />   \<img src="[https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white](https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)" alt="TypeScript 6" />   \<img src="[https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)" alt="Vite 8" />   \<img src="[https://img.shields.io/badge/License-MIT-green?style=for-the-badge](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)" alt="MIT License" /> \</p>

---

## Descripción

**LabGuardian AI** es un proyecto orientado al desarrollo de una plataforma inteligente para el entorno de laboratorio. Este repositorio contiene el frontend de la aplicación, encargado de proporcionar la interfaz de usuario y comunicarse con los servicios del backend.

La aplicación está desarrollada con React y TypeScript, utilizando Vite como herramienta de desarrollo y compilación. La comunicación con el backend se realiza mediante peticiones HTTP a una API REST construida con FastAPI.

## Tecnologías

| Tecnología       | Uso                               |
| ---------------- | --------------------------------- |
| React 19         | Construcción de interfaces        |
| TypeScript 6     | Tipado estático                   |
| Vite 8           | Desarrollo y compilación          |
| React Router DOM | Navegación entre vistas           |
| Axios            | Comunicación HTTP con la API      |
| Recharts         | Visualización de datos y gráficas |
| Lucide React     | Iconografía                       |
| ESLint           | Análisis estático del código      |

## Arquitectura general

El frontend funciona como cliente de la API REST del proyecto.

```text
┌─────────────────────────────────────┐
│          LabGuardian AI             │
│              Frontend                │
│                                      │
│          React + TypeScript          │
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │  Vistas  │  │  Componentes UI  │  │
│  └──────────┘  └──────────────────┘  │
│                                      │
│          Axios / HTTP Client         │
└──────────────────┬──────────────────┘
                   │
                   │ REST API
                   ▼
┌─────────────────────────────────────┐
│               Backend               │
│               FastAPI                │
│                                      │
│       Servicios y procesamiento      │
│                                      │
└─────────────────────────────────────┘
```

## Requisitos previos

Antes de comenzar, asegúrate de tener instalado:

- [Node.js](https://nodejs.org/)
- npm (incluido con Node.js).
- Git.
- El backend de LabGuardian AI disponible para utilizar las funcionalidades que requieren conexión con la API.

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/isairey/FrontEnd-LabGuardianIA.git
```

### 2. Entrar al proyecto

```bash
cd FrontEnd-LabGuardianIA
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Configurar variables de entorno

Crear el archivo `.env` a partir de la plantilla:

```bash
cp .env.example .env
```

En Windows PowerShell también puedes utilizar:

```powershell
Copy-Item .env.example .env
```

Configurar las variables según el entorno:

```env
# APPLICATION
VITE_APP_NAME=LabGuardian AI
VITE_APP_VERSION=1.0.0
VITE_APP_ENV=development

# BACKEND API
VITE_API_URL=http://127.0.0.1:8000/api/v1

# DEVELOPMENT
VITE_DEBUG=true
VITE_USE_MOCK_DATA=false

# DASHBOARD
VITE_DASHBOARD_REFRESH_INTERVAL=30000

# LOCALIZATION
VITE_APP_LOCALE=es-MX
VITE_APP_TIMEZONE=America/Mexico_City
```

> La URL `VITE_API_URL` debe apuntar a la dirección donde se encuentre ejecutándose el backend.

### 5. Ejecutar en desarrollo

```bash
npm run dev
```

Vite mostrará en la terminal la dirección local para abrir la aplicación en el navegador.

## Scripts disponibles

| Comando           | Descripción                                                                  |
| ----------------- | ---------------------------------------------------------------------------- |
| `npm run dev`     | Inicia el servidor de desarrollo.                                            |
| `npm run build`   | Ejecuta la comprobación de TypeScript y genera la compilación de producción. |
| `npm run preview` | Permite previsualizar la compilación.                                        |
| `npm run lint`    | Ejecuta ESLint para revisar el código.                                       |

## Compilación para producción

Para generar la versión optimizada:

```bash
npm run build
```

Los archivos de producción se generan en el directorio:

```text
dist/
```

Para visualizar la compilación localmente:

```bash
npm run preview
```

## Configuración de la API

El frontend utiliza una API REST desarrollada con FastAPI.

La dirección base se configura mediante:

```env
VITE_API_URL=http://127.0.0.1:8000/api/v1
```

La comunicación con el backend se realiza mediante Axios.

Para trabajar con funcionalidades que dependen de información del servidor, es necesario tener el backend ejecutándose y configurar correctamente la URL de conexión.

## Variables de entorno

| Variable                          | Descripción                                               |
| --------------------------------- | --------------------------------------------------------- |
| `VITE_APP_NAME`                   | Nombre de la aplicación.                                  |
| `VITE_APP_VERSION`                | Versión de la aplicación.                                 |
| `VITE_APP_ENV`                    | Entorno de ejecución.                                     |
| `VITE_API_URL`                    | URL base de la API.                                       |
| `VITE_DEBUG`                      | Habilita información de depuración.                       |
| `VITE_USE_MOCK_DATA`              | Activa o desactiva datos simulados.                       |
| `VITE_DASHBOARD_REFRESH_INTERVAL` | Intervalo de actualización del dashboard en milisegundos. |
| `VITE_APP_LOCALE`                 | Configuración regional.                                   |
| `VITE_APP_TIMEZONE`               | Zona horaria de la aplicación.                            |

**Importante:** Las variables con prefijo `VITE_` se exponen al código del navegador. No almacenes contraseñas, claves privadas ni credenciales sensibles en ellas.

## Tecnologías del ecosistema

LabGuardian AI contempla una arquitectura con frontend y backend independientes:

- **Frontend:** React, TypeScript y Vite.
- **Backend:** Python y FastAPI.
- **Inteligencia artificial:** procesamiento y modelos de aprendizaje automático.
- **Base de datos:** PostgreSQL.

Este repositorio corresponde exclusivamente al frontend.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE` para conocer sus condiciones de uso.

## Autor

**Isaí Reyes Peña**

- GitHub: [@isairey](https://github.com/isairey)
- Proyecto: [FrontEnd-LabGuardianIA](https://github.com/isairey/FrontEnd-LabGuardianIA)

---

\<p align="center">
&#x20; Desarrollado como parte del proyecto \<strong>LabGuardian AI\</strong>.
\</p>

