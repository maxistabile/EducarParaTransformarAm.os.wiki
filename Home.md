# Educar para Transformar – Sistema de gestión web

Sistema de gestión del Centro Educativo «Educar para Transformar» (Grupo 13 – Am.os: Jara, Agostina · Stabile, Maximiliano).

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | React + TypeScript (Vite), React Router, Tailwind |
| Backend / lógica | Supabase: Auth, PostgREST, Row Level Security y Edge Functions |
| Base de datos | PostgreSQL (Supabase) |
| Despliegue | Vercel (producción en cada merge a `main`, preview por rama) |
| Calidad | ESLint, Husky + lint-staged, Vitest, Cypress, GitHub Actions, Codacy |

## Cómo ejecutar el proyecto

1. `cd frontend` y `npm install` (también activa el pre-commit de Husky).
2. Copiar `frontend/.env.example` como `frontend/.env` y completar `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.
3. `npm run dev` → http://localhost:5173

## Flujo de trabajo

1. Crear una rama corta por cambio: `feat/…`, `fix/…`, `test/…`, `chore/…`.
2. Commits con Conventional Commits (`feat:`, `fix:`, `test:`, `chore:`, `docs:`, `perf:`, `ci:`, `refactor:`).
3. Antes de cada commit, Husky ejecuta ESLint sobre los archivos modificados y bloquea el commit si hay errores.
4. Abrir un Pull Request hacia `main` completando la plantilla y vinculando la Issue (`Closes #n`).
5. La CI (GitHub Actions) ejecuta lint, pruebas unitarias y build; Codacy y Vercel agregan sus checks.
6. El otro integrante revisa el PR con el checklist y lo aprueba (`main` está protegida: PR obligatorio, 1 aprobación y CI en verde).
7. Al fusionar, Vercel despliega a producción y la Issue se cierra; la tarjeta pasa a **Done** en el tablero Kanban.

## Pruebas

| Tipo | Herramienta | Comando |
|---|---|---|
| Unitarias | Vitest | `cd frontend` → `npm test` |
| Lint | ESLint | `cd frontend` → `npm run lint` |
| Extremo a extremo y regresión | Cypress | `cd e2e` → `npx cypress run` (requiere `e2e/credenciales.json`) |

## Usuarios de prueba

Las credenciales de los usuarios de prueba (Administrador y Tutor) no se publican en el repositorio. Se guardan localmente en `e2e/credenciales.json`, que está excluido por `.gitignore`.
