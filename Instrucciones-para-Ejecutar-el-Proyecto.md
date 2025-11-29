# Instrucciones para Ejecutar el Proyecto

Este proyecto está compuesto por dos aplicaciones independientes:

Backend (FastAPI) – Gestión de usuarios, autenticación, agencias, publicaciones y lógica del sistema.

Frontend (React + Vite) – Interfaz web para usuarios, agencias y administradores.

Ambos deben ejecutarse de forma local para un funcionamiento correcto.


## 1. Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

* Python 3.11+

* Node.js (LTS) + npm

* Git (opcional pero recomendado)

* Servicios externos necesarios

* Credenciales de Supabase (URL y API Key)

* API Key de OpenAI

***

# **Ejecución del Frontend (React + Vite)**

**Ruta del proyecto frontend:**
**FrontendWeb_reto3/**

### 1.1. Instalar dependencias


En una nueva terminal (puedes dejar el backend corriendo), ubícate en la carpeta:

> cd FrontendWeb_reto3

Instala las dependencias de Node:

> npm install

Esto instalará React, React Router, Vite, Tailwind, etc.

***


### 1.2. Configurar URL del backend


El frontend utiliza la variable VITE_API_URL para conectarse a la API:

`const RAW_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000'`


En la raíz de FrontendWeb_reto3, crea un archivo .env (o .env.local) con:

`VITE_API_URL=http://localhost:8000`


Si más adelante despliegas el backend en otra URL, solo deberás actualizar este valor.

***


### 1.3. Levantar el servidor de desarrollo del frontend


Con las dependencias instaladas y el .env configurado:

npm run dev


Vite mostrará en consola la URL local, típicamente:

`http://localhost:5173`

Abre esa dirección en el navegador.
A partir de ahí podrás:

> Iniciar sesión

> Navegar por el dashboard

Probar las vistas por rol (usuario/agencia) según los usuarios que tengas configurados en el backend/Supabase.

***

## 2. Orden recomendado de ejecución

Iniciar backend:

Activar entorno virtual

`uvicorn main:app --reload --port 8000`

Iniciar frontend:

`npm run dev`

Acceder desde el navegador al frontend `(http://localhost:5173)` y usar la aplicación con los roles definidos en tu backend.

***
