# Futurama - Planet Express

Sitio web temático de Planet Express con frontend estático y backend en Node.js / Express conectado a PostgreSQL.

## Estructura del repositorio

```text
futurama_maxi/
├── backend/                          # Servidor Express y SQL de PostgreSQL
│   ├── server.js                     # API REST (/api, /api/personajes) y servidor de frontend/
│   ├── crear_base_datos_personajes.sql
│   ├── package.json
│   └── package-lock.json
├── frontend/                         # Archivos públicos del sitio web
│   ├── index.html                    # Página principal
│   ├── api.html                      # Explorador de tripulación (API / JSON)
│   ├── trabajo.html                  # Explorador conectado a PostgreSQL
│   ├── curriculum.html               # Currículum Vitae
│   ├── portafolio.html               # Portafolio de proyectos
│   ├── css/                          # Hojas de estilo
│   ├── js/                           # Scripts del frontend
│   ├── json/                         # Respaldo local de personajes
│   ├── img/                          # Imágenes de Futurama
│   └── images/                       # Imágenes de CV y portafolio
├── .env.example                      # Plantilla de variables de entorno
├── .gitignore
├── package.json                      # Scripts principales (npm start / npm run dev)
└── render.yaml                       # Configuración de despliegue en Render
```

## Cómo ejecutarlo localmente

1. Instala las dependencias en la raíz del proyecto:
   ```bash
   npm install
   ```
2. (Opcional, para usar PostgreSQL local) Copia `.env.example` a `.env` y completa tus credenciales de PostgreSQL. Al iniciar, el backend crea las tablas y datos iniciales desde `backend/crear_base_datos_personajes.sql` si aún no existen.
3. Inicia el servidor:
   ```bash
   npm start
   ```
   O en modo desarrollo con recarga automática:
   ```bash
   npm run dev
   ```
4. Abre `http://localhost:3000` en tu navegador.

## Despliegue en Render

El archivo `render.yaml` configura el servicio web (`npm install` y `npm start`) junto con la base de datos PostgreSQL (`personajes-db`) inyectando `DATABASE_URL`. El servidor Express sirve automáticamente `frontend/` en `/` y expone la API bajo `/api/*`.
