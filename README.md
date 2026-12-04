# NutriComunidad · Frontend

Aplicación web de **NutriComunidad**, una plataforma que reduce el desperdicio de alimentos y combate
la inseguridad alimentaria conectando **comercios** que donan excedentes, **organizaciones sociales**
que los distribuyen y **familias beneficiarias** que reciben apoyos y recetas accesibles.

Este repositorio contiene el frontend. Consume la API REST de
[NutriComunidadAPI](https://github.com/DiegoNIX75/NutriComunidadAPI).

## Integrantes

| Autor | Contacto |
| --- | --- |
| Diego Alberto Juárez Angulo | diegoangulo967@gmail.com |
| Gael Alejandro Cerrillo Escanero | gace220106@gmail.com |

## Objetivo del frontend

Ofrecer a cada tipo de usuario un panel con sus tareas principales, conectado en tiempo real a la API:

- **Administrador:** gestiona usuarios, comercios, organizaciones, beneficiarios, recetas y el catálogo de alimentos.
- **Beneficiario:** consulta el menú de recetas según sus preferencias y alergias, envía solicitudes de apoyo y revisa sus donaciones.
- **Comercio:** registra los productos que dona y consulta su historial de donaciones.
- **Organización:** procesa las solicitudes de las familias, registra entregas y administra su inventario y lotes.

## Tecnologías

- [Vite 8](https://vite.dev/) (servidor de desarrollo y build multipágina)
- HTML, CSS y JavaScript con módulos ES, **sin frameworks**
- `fetch` nativo para consumir la API
- Autenticación con JWT guardado en `localStorage`

## Características principales

- Portada pública e inicio de sesión con redirección según el rol.
- Página de registro (`Pages/registro.html`) que crea la cuenta y los datos del rol (beneficiario, comercio u organización) en una sola operación. *Actualmente no tiene enlace desde el login; se accede por su URL.*
- Protección de páginas privadas por sesión y rol, con cierre de sesión y manejo de sesión expirada.
- Cliente HTTP centralizado con manejo de errores (400, 401, 403, 404, 409, 500, 503 y errores de conexión).
- Estados de carga, vacíos y de error en todas las pantallas; confirmación de acciones destructivas.
- Diseño responsive con menú lateral desplegable en móviles.

## Estructura del proyecto

```
index.html                 Portada pública
login.html                 Inicio de sesión
vite.config.js             Build multipágina (toma todos los .html de la raíz y de Pages/)
vercel.json                Configuración de despliegue en Vercel
.env.example               Plantilla de variables de entorno
Pages/
  registro.html
  admin/                   usuarios, comercios, organizaciones, beneficiarios, recetas, alimentos
  beneficiario/            menu, perfil, solicitud, donaciones-recibidas, donaciones-solicitadas
  comercio/                mi-comercio, productos
  organizacion/            mi-organizacion, solicitudes, donaciones
src/
  css/                     normalize, global (variables y componentes), portada, acceso, panel
  img/                     emblema, íconos y recetas/ (imágenes de recetas)
  partials/                encabezado-panel, barra-lateral, encabezado-pagina
  js/
    config.js              URL base de la API (VITE_API_URL)
    api/                   client.js (fetch central) y un módulo por recurso
    auth/                  session.js, guard.js, roles.js
    layout/panel.js        Encabezado, menú lateral y protección de cada panel
    ui/                    utilidades de interfaz (tablas, modales, formularios, avisos…)
    pages/                 lógica de cada página (misma ruta que su HTML)
```

## Requisitos previos

- [Node.js](https://nodejs.org/) 20 o superior (incluye npm)
- Git
- La API de NutriComunidad en ejecución (local o desplegada)

## Instalación

```bash
git clone https://github.com/DiegoNIX75/NutriComunidad.git
cd NutriComunidad
git switch develop
npm install
```

## Variables de entorno

| Variable | Descripción | Ejemplo |
| --- | --- | --- |
| `VITE_API_URL` | URL base de la API, **sin `/` al final** | `http://localhost:8080` |

Crea un archivo `.env.local` en la raíz (no se sube al repositorio) a partir de `.env.example`:

```env
VITE_API_URL=http://localhost:8080
```

Vite inserta esta variable **al construir** el proyecto: si la cambias, reinicia `npm run dev` o vuelve
a desplegar en Vercel.

## Ejecución local

```bash
npm run dev       # servidor de desarrollo en http://localhost:5173
npm run build     # genera la carpeta dist/
npm run preview   # sirve el build para probarlo
```

## Conexión con el backend

- Todas las peticiones pasan por `src/js/api/client.js`, que usa `VITE_API_URL` y agrega
  `Authorization: Bearer <token>` cuando hay sesión.
- El backend debe permitir el origen del frontend en su variable `CORS_ORIGENES`
  (por ejemplo `http://localhost:*` en local y el dominio de Vercel en producción, sin `/` final).
- Roles y página de inicio después del login:

| Rol | Página de inicio |
| --- | --- |
| Administrador | `Pages/admin/usuarios.html` |
| Beneficiario | `Pages/beneficiario/menu.html` |
| Comercio | `Pages/comercio/mi-comercio.html` |
| Organizacion | `Pages/organizacion/mi-organizacion.html` |

Si aparece «No fue posible conectar con el servidor», revisa en DevTools (F12) → Network: casi siempre
es CORS (el dominio no está en `CORS_ORIGENES`) o una `VITE_API_URL` sin `https://`.

## Despliegue

- **Frontend:** Vercel. Importar el repositorio (framework **Vite**, salida `dist`, rama de producción `main`)
  y definir `VITE_API_URL` en *Environment Variables*. Cada cambio en `main` se publica automáticamente.
- **API:** Render (repositorio [NutriComunidadAPI](https://github.com/DiegoNIX75/NutriComunidadAPI)).
- La URL pública del sitio se muestra en la sección *About → Website* de este repositorio en GitHub.