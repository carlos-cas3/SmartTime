# SmartTime

Aplicación web de organización académica para estudiantes: reúne calendario, actividades (exámenes, proyectos y extras), carga semanal, reportes y notificaciones. El backend es una API REST en Express + Supabase y el frontend una SPA en React 19 + Vite.

Demo (solo frontend): https://smart-time-gamma.vercel.app

> La demo pública sirve como vista de la interfaz: `frontend/src/utils/api.js` fija `API_BASE_URL = "http://localhost:3000"`, así que el inicio de sesión y los datos requieren levantar el backend en local.

## Funcionalidades

- Autenticación: registro e inicio de sesión con JWT y contraseñas cifradas con bcrypt
- Dashboard con gráficos (recharts, @nivo/radial-bar)
- Calendario (react-big-calendar) y actividades: exámenes, proyectos, extras
- Carga semanal y reportes
- Perfil, configuración y notificaciones

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | React 19, Vite, React Router, recharts, @nivo/radial-bar, react-big-calendar, lucide-react |
| Backend | Node.js + Express, Supabase (PostgreSQL), jsonwebtoken, bcryptjs |
| Calidad | ESLint (frontend) y Lighthouse CI en GitHub Actions (`.github/workflows/lighthouse.yml`) |

## Estructura

```
SmartTime/
├── backend/
│   ├── src/app.js              # Express: CORS, JSON, rutas /auth y /users, /health
│   ├── src/index.js            # arranque (dotenv, PORT)
│   ├── src/config/supabase.js  # cliente Supabase
│   ├── src/controllers/        # auth.controllers.js
│   ├── src/routes/             # auth.routes.js, user.routes.js
│   ├── src/middlewares/        # auth.middleware.js (JWT)
│   ├── src/services/           # auth.service.js
│   └── src/data/               # datos de apoyo
└── frontend/
    ├── src/features/           # auth, dashboard, calendar, cargaSemanal, assignments, reports, profile, ...
    ├── src/utils/api.js        # fetch al backend (API_BASE_URL)
    └── src/pages/
```

## API

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/register` | Registro (`nombre`, `codigo`, `correo`, `facultad`, `password`) |
| POST | `/auth/login` | Inicio de sesión; devuelve el JWT |
| GET | `/users/me` | Usuario autenticado (cabecera `Authorization: Bearer <token>`) |
| GET | `/health` | Estado del backend |

## Variables de entorno (backend/.env)

```env
PORT=3000
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your-service-role-key
JWT_SECRET=your-jwt-secret
```

La plantilla está en `backend/.env.example`. Si falta `JWT_SECRET` el código usa un valor por defecto débil (`123456789abcdef`): definirla siempre.

## Ejecutar en local

Requisitos: Node.js 18+ y un proyecto Supabase con la tabla `users` que usa `auth.service` (`id`, `nombre`, `codigo`, `correo`, `facultad`, `password`, `rol`). El repositorio no incluye el SQL de creación de esa tabla.

Backend (puerto 3000):

```bash
cd backend
npm ci
cp .env.example .env    # completar
npm run dev
```

Frontend (puerto 5173):

```bash
cd frontend
npm ci
npm run dev             # http://localhost:5173
```

## Pruebas y calidad

- Frontend: `npm run build` compila con Vite (aviso de chunk > 500 kB); `npm run lint` reporta 10 errores de variables sin usar. No hay pruebas unitarias configuradas.
- Backend: sin pruebas automatizadas (el script `test` no está definido).
- CI: `lighthouse.yml` construye el frontend, lo sirve con `serve` y ejecuta Lighthouse CI sobre `/`, `/dashboard`, `/calendario` y las vistas de actividades.

## Despliegue

- Frontend en Vercel: https://smart-time-gamma.vercel.app
- Pendiente para una demo funcional de punta a punta: mover `API_BASE_URL` a una variable (`VITE_API_URL`) y desplegar el backend (p. ej. Render) con sus variables de entorno.

## Notas

- CORS abierto en el backend (`app.use(cors())`): cómodo en local, conviene restringirlo en producción.
- El frontend no usa variables de entorno, por eso no tiene `.env.example`.
