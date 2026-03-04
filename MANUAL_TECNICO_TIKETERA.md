# Manual Técnico - Aplicación Tiketera

## Índice General (Actualizado)

- FRONTEND (React)
  - 1. Introducción al Frontend (visión, arquitectura, estructura, tecnologías)
  - 2. Requisitos y Configuración (Node/npm, dependencias, .env)
  - 3. Estructura del Proyecto (components, pages, services, routes, layouts, utils)
  - 4. Configuración y Ejecución (scripts, dev, build, testing)
  - 5. Sistema de Rutas (App.js, rutas públicas/protegidas, HOCs, AuthRoutes)
  - 6. Manejo de Estado y Servicios (hooks, servicios API, auth, errores)
  - 7. Componentes Principales (reutilizables, páginas, estilos)
  - 8. Integración con Backend (API base, fetch, JWT, manejo de respuestas)
  - 9. Seguridad del Frontend (tokens, rutas protegidas, validación)
  - 10. Build y Despliegue (build, producción, optimización)

- BACKEND (ASP.NET Core)
  - 1. Introducción (visión, arquitectura por capas, patrones, tecnologías)
  - 2. Requisitos y Configuración (SDK, MySQL, appsettings)
  - 3. Estructura del Proyecto (Controllers, Services, Repositories, DTOs, Models, Data, Authorization, Migrations, Scripts)
  - 4. Configuración de la Aplicación (CORS, JWT, DI, OpenAPI)
  - 5. Modelo de Datos (AppDbContext, entidades, relaciones, migraciones)
  - 6. Capa de Repositorios (patrón, repos implementados, EF Core)
  - 7. Capa de Servicios (lógica, validaciones, transacciones, integraciones)
  - 8. Controladores y Endpoints (Tareas, Admin, Auth, códigos HTTP)
  - 9. Autenticación y Autorización (JWT, claims, políticas y handlers)
  - 10. Módulos Principales
    - 10.1 Tareas (modelo, DTOs, endpoints, comentarios, calificación, evidencias)
    - 10.2 Áreas (modelo, endpoints)
    - 10.3 Categorías (modelo, endpoints)
    - 10.4 Subcategorías (endpoints)
    - 10.5 Usuarios (auth, perfiles, recuperación)
    - 10.6 Roles y Permisos (RBAC)
    - 10.7 Parámetros y Detalles (config dinámica)
    - 10.8 Sede-Departamento (clave compuesta)
    - 10.9 Integración con Google Drive
    - 10.10 Sistema de Emails
    - 10.11 Información Personal
    - 10.12 Tareas (ampliado: comentarios, calificación, reporte)
    - 10.13 Estadísticas de Tareas (métricas y reportes)

- 11. Servicios de Integración (Google Drive, Email)
- 12. Scripts SQL (actualización, verificación, pruebas, documentación; backups y rollback)
- 13. Migraciones de Base de Datos (lista de migraciones y comandos EF)
- 14. Seguridad (JWT, CORS, validación, secrets, cabeceras, rate limiting)
- 15. Logging y Monitoreo (niveles, destinos, health checks)
- 16. Testing (unitario, integración, endpoints, E2E frontend)
- 17. Build y Despliegue (build/publish, ambientes, Docker, Nginx, CI/CD)
- 18. Troubleshooting (problemas comunes, soluciones, logs)
- 19. Estándares de Código (analizadores, ESLint/Prettier, PRs, branching)
- INTEGRACIÓN FRONTEND-BACKEND
  - 1. Flujo de Autenticación (login, tokens, HOCs)
  - 2. Comunicación API (headers, errores, CORS, códigos HTTP)
  - 3. Variables de Entorno (frontend y backend por ambiente)
- ANEXOS
  - A. Glosario
  - B. Diagramas (Arquitectura, ER, Flujo)
  - C. Referencias y Recursos
  - D. Checklist de Despliegue

## Índice

### FRONTEND (React)

#### 1. Introducción al Frontend

**1.1. Visión General**

El frontend de la aplicación Tiketera es una Single Page Application (SPA) desarrollada con React que proporciona una interfaz de usuario moderna y responsiva para la gestión de tickets y tareas. La aplicación permite a los usuarios crear, visualizar, actualizar y gestionar tareas técnicas, mientras que administradores y personal de soporte pueden administrar usuarios, áreas, categorías y obtener estadísticas.

**Funcionalidades principales:**
- Sistema de autenticación con JWT
- Gestión de tareas (creación, visualización, edición)
- Panel de administración (usuarios, roles, permisos, configuraciones)
- Interfaz de soporte técnico
- Sistema de comentarios y evidencias
- Calificación de tareas

**1.2. Arquitectura de la Aplicación**

La aplicación sigue una arquitectura basada en componentes React con las siguientes características:

- **Patrón de Componentes**: Componentes funcionales con hooks de React
- **Routing**: React Router DOM para navegación
- **Servicios**: Capa de servicios para comunicación con API
- **Higher-Order Components (HOCs)**: Protección de rutas con `withAuth` y `withAuthAdmin`
- **Estado Local**: Uso de `useState` y `useEffect` para manejo de estado
- **Autenticación**: Token JWT almacenado en localStorage

**1.3. Estructura de Directorios**

```
src/
├── components/          # Componentes reutilizables
│   ├── styles/        # Estilos de componentes
│   └── *.js            # Botones, formularios, tablas
├── pages/              # Páginas de la aplicación
│   ├── Admin/          # Páginas administrativas
│   ├── Auth/           # Páginas de autenticación
│   └── tasks/          # Páginas de tareas
├── services/           # Servicios de API
│   ├── Admin/          # Servicios de administración
│   └── Auth/           # Servicios de autenticación
├── routes/             # Configuración de rutas
├── layouts/            # Layouts reutilizables
├── utils/              # Utilidades
├── App.js              # Componente raíz
├── App.css             # Estilos globales
├── index.js            # Punto de entrada
└── index.css           # Estilos base
```

**1.4. Tecnologías Utilizadas**

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| React | 19.1.0 | Framework principal |
| React Router DOM | 7.6.0 | Manejo de rutas |
| react-scripts | 5.0.1 | Herramientas de desarrollo |
| jwt-decode | 4.0.0 | Decodificación de tokens JWT |
| @testing-library | 6.6.3 | Testing |

---

#### 2. Requisitos y Configuración del Entorno

**2.1. Requisitos del Sistema**

- **Node.js**: Versión 14.x o superior
- **npm**: Versión 6.x o superior (incluido con Node.js)
- **Navegador**: Chrome, Firefox, Safari o Edge (versiones recientes)
- **Sistema Operativo**: Windows, macOS o Linux

**2.2. Instalación de Node.js y npm**

1. Descargar Node.js desde [nodejs.org](https://nodejs.org/)
2. Ejecutar el instalador y seguir las instrucciones
3. Verificar la instalación:
```bash
node --version
npm --version
```

**2.3. Instalación de Dependencias**

Navegar al directorio del proyecto y ejecutar:

```bash
cd frontendTiketera/frontend-tiketera
npm install
```

Esto instalará todas las dependencias listadas en `package.json`.

**2.4. Variables de Entorno y Configuración**

La aplicación utiliza variables de entorno para configuración. Crear un archivo `.env` en la raíz del proyecto:

```env
REACT_APP_API_URL=http://localhost:5000/api/
```

**Variables configuradas:**
- `REACT_APP_API_URL`: URL base del backend API

**Nota**: Todas las variables deben comenzar con `REACT_APP_` para ser accesibles en la aplicación.

---

#### 3. Estructura del Proyecto

**3.1. Descripción de Directorios**

**src/components/** - Componentes reutilizables:
- `CalificarTareaButton.js` - Botón para calificar tareas
- `CambiarAreaButton.js` - Botón para cambiar área
- `CambiarCategoriaButton.js` - Botón para cambiar categoría
- `ComentarioButton.js` - Botón para comentarios
- `CreateButton.js` - Botón genérico de creación
- `DeleteButton.js` - Botón genérico de eliminación
- `EditButton.js` - Botón genérico de edición
- `ViewButton.js` - Botón genérico de visualización
- `EvidenciaButton.js` - Botón para evidencias
- `GestionarPermisosModal.js` - Modal de gestión de permisos
- `Modal.js` - Modal genérico
- `PrioridadButton.js` - Botón de prioridad
- `ReusableForm.js` - Formulario reutilizable
- `ReusableSearchBar.js` - Barra de búsqueda reutilizable
- `ReusableTable.js` - Tabla reutilizable
- `Sidebar.js` - Barra lateral de navegación

**src/pages/** - Páginas de la aplicación:

- **Admin/** - Panel de administración:
  - `AdminPanel.js` - Panel principal de administración
  - `AreaPage.js` - Gestión de áreas
  - `CategoriaPage.js` - Gestión de categorías
  - `EstadisticasPage.js` - Estadísticas
  - `ParametrosPage.js` - Gestión de parámetros
  - `PermisosPage.js` - Gestión de permisos
  - `RolPage.js` - Gestión de roles
  - `AdministrarUsuariosPage.js` - Gestión de usuarios
  - `VerTareasAreaPage.js` - Visualización de tareas por área

- **Auth/** - Autenticación:
  - `LoginPage.js` - Página de login
  - `RegisterPage.js` - Registro de usuarios
  - `RegisterManualStep1.js` - Registro manual paso 1
  - `RegisterManualStep2.js` - Registro manual paso 2
  - `forgotPasswordPage.js` - Recuperación de contraseña
  - `ValidateCodePage.js` - Validación de código
  - `ResetPasswordPage.js` - Restablecimiento de contraseña
  - `ChangePasswordPage.js` - Cambio de contraseña
  - `UserPage.js` - Información del usuario

- **tasks/** - Gestión de tareas:
  - `CrearTareaPage.jsx` - Crear tarea
  - `VerTareasPage.js` - Ver tareas

- Páginas principales:
  - `HomePage.js` - Página de inicio
  - `SoportePage.js` - Página de soporte
  - `TareasCompletarPage.js` - Tareas a completar
  - `TareasCalificacionPage.js` - Tareas a calificar

**src/services/** - Servicios de API:

- **Admin/** - Servicios administrativos:
  - `areaService.js` - Gestión de áreas
  - `categoriaService.js` - Gestión de categorías
  - `subcategoriaService.js` - Gestión de subcategorías
  - `parametroService.js` - Gestión de parámetros
  - `detalleParametroService.js` - Gestión de detalles
  - `rolService.js` - Gestión de roles
  - `permisosService.js` - Gestión de permisos
  - `rolPermisosService.js` - Gestión de rol-permisos
  - `sedeDepartamentoService.js` - Gestión de sedes
  - `tareasAdminService.js` - Gestión administrativa de tareas
  - `tareasSinResponsableService.js` - Tareas sin responsable

- **Auth/** - Servicios de autenticación:
  - `loginService.js` - Servicio de login
  - `userService.js` - Servicio de usuarios
  - `personalInfoService.js` - Información personal
  - `forgotPasswordServer.js` - Recuperación de contraseña

- Servicios generales:
  - `tareasService.js` - Servicio de tareas
  - `tareasResponsableService.js` - Tareas como responsable

**src/routes/** - Configuración de rutas:
- `withAuth.js` - HOC para rutas protegidas
- `withAuthAdmin.js` - HOC para rutas de administrador
- `AuthRoutes.js` - Rutas de autenticación
- `AdminRoutes.js` - Rutas de administración

**src/layouts/** - Layouts:
- `SoporteLayout.js` - Layout para soporte técnico

**src/utils/** - Utilidades:
- `fecha.js` - Utilidades para fechas

---

#### 4. Configuración y Ejecución

**4.1. Scripts Disponibles**

Scripts definidos en `package.json`:

```bash
npm start        # Inicia el servidor de desarrollo
npm build        # Compila la aplicación para producción
npm test         # Ejecuta las pruebas
npm eject        # Expone la configuración de React (irreversible)
```

**4.2. Modo Desarrollo**

Iniciar el servidor de desarrollo:

```bash
npm start
```

Esto iniciará la aplicación en `http://localhost:3000` con:
- Hot reload automático
- Mensajes de error en consola
- Source maps para debugging
- OpenAPI/Swagger accesible en desarrollo

**Características del modo desarrollo:**
- Recarga automática al guardar cambios
- Errores visuales en pantalla
- Consola de desarrollo con información detallada

**4.3. Compilación para Producción**

Generar el build optimizado:

```bash
npm run build
```

Esto crea la carpeta `build/` con:
- JavaScript minificado y optimizado
- CSS optimizado
- Assets optimizados
- Código dividido en chunks para mejor rendimiento

**Contenido de build/:**
```
build/
├── index.html           # HTML principal
├── static/
│   ├── css/            # Estilos compilados
│   ├── js/             # JavaScript compilado
│   └── media/          # Media assets
├── asset-manifest.json # Manifesto de assets
└── manifest.json       # PWA manifest
```

**4.4. Testing**

Ejecutar tests:

```bash
npm test
```

Características:
- Framework: Jest + React Testing Library
- Cobertura de componentes
- Tests de integración
- Configuración en `package.json`

---

#### 5. Sistema de Rutas

**5.1. Configuración de React Router**

La aplicación utiliza React Router DOM v7.6.0 para manejo de rutas. La configuración principal se encuentra en `App.js`:

```1:34:frontendTiketera/frontend-tiketera/src/App.js
import React from 'react';
import './App.css';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import AdminPanel from './pages/Admin/AdminPanel';
import CrearTareaPage from './pages/tasks/CrearTareaPage';
import AuthRoutes from './routes/AuthRoutes';
import HomePage from './pages/HomePage';
import SoportePage from './pages/SoportePage';
import TareasCompletarPage from './pages/TareasCompletarPage';
import withAuthAdmin from './routes/withAuthAdmin';
import withAuth from './routes/withAuth';
import VerTareasPage from './pages/tasks/VerTareasPage';
import VerTareasAreaPage from './pages/Admin/VerTareasAreaPage';
import AdministrarUsuariosPage from './pages/Admin/AdministrarUsuariosPage';
import RegisterPage from './pages/Auth/RegisterPage';
import ChangePasswordPage from './pages/Auth/ChangePasswordPage';
import TareasCalificacionPage from './pages/TareasCalificacionPage';

const AdminPanelProtected = withAuthAdmin(AdminPanel);
const HomePageProtected = withAuth(HomePage);
const CrearTareaPageProtected = withAuth(CrearTareaPage);
const VerTareasPageProtected = withAuth(VerTareasPage);
const VerTareasAreaPageProtected = withAuth(VerTareasAreaPage);
const SoportePageProtected = withAuth(SoportePage);
const TareasCompletarPageProtected = withAuth(TareasCompletarPage);
const AdministrarUsuariosSoporteProtected = withAuth(AdministrarUsuariosPage);
const RegisterSoporteProtected = withAuth(RegisterPage);
const ChangePasswordPageProtected = withAuth(ChangePasswordPage);
const TareasCalificacionProtected = withAuth(TareasCalificacionPage);
```

**5.2. Rutas Principales**

Rutas públicas y protegidas definidas en `App.js`:

**Rutas Públicas:**
- `/auth/*` - Rutas de autenticación (login, registro, etc.)

**Rutas Protegidas (requieren autenticación):**
- `/home` - Página de inicio
- `/crear-tarea` - Crear nueva tarea
- `/tareas` - Ver tareas
- `/soporte` - Página de soporte
- `/tareas-completar` - Tareas a completar
- `/cambiar-contrasena` - Cambiar contraseña
- `/tareas-calificacion` - Tareas a calificar

**Rutas Administrativas:**
- `/admin/*` - Panel de administración (requiere rol admin o soporte)

**Rutas de Soporte:**
- `/soporte/ver-tareas-area` - Ver tareas por área
- `/soporte/administrar-usuarios` - Administrar usuarios
- `/soporte/crear-usuario` - Crear usuario

**Ruta Catch-All:**
- `/*` - Redirige a página de bienvenida

**5.3. Rutas Protegidas**

Se implementan dos Higher-Order Components (HOCs) para protección de rutas:

**withAuth** - Protección general:
```1:25:frontendTiketera/frontend-tiketera/src/routes/withAuth.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { jwtDecode } from 'jwt-decode';

const withAuth = (WrappedComponent) => {
  const AuthComponent = (props) => {
    const token = localStorage.getItem('authToken');

    if (!token) {
      return <Navigate to="/auth/login" replace />;
    }

    try {
      jwtDecode(token); // Solo para validar el token
      return <WrappedComponent {...props} />;
    } catch (error) {
      console.error("Error decodificando el token:", error);
      return <Navigate to="/auth/login" replace />;
    }
  };

  return AuthComponent;
};

export default withAuth;
```

- Verifica token en localStorage
- Decodifica y valida el token JWT
- Redirige a login si el token es inválido o no existe

**withAuthAdmin** - Protección para administradores:
```1:36:frontendTiketera/frontend-tiketera/src/routes/withAuthAdmin.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { jwtDecode } from 'jwt-decode';

const withAuthAdmin = (WrappedComponent) => {
  const AuthComponent = (props) => {
    const token = localStorage.getItem('authToken');

    if (!token) {
      // No hay token, redirigir a la página de login
      return <Navigate to="/auth/login" replace />;
    }

    try {
      const decodedToken = jwtDecode(token);
      // Asumo que el rolid está en el payload del token
      const userRoleId = decodedToken.rolId; 

      if (userRoleId === "1" || userRoleId === "3") {
        // Si el rol es 1 (admin) o 3 (soporte técnico), renderiza el componente
        return <WrappedComponent {...props} />;
      } else {
        // Si el rol no es 1 ni 3, redirigir a la página de inicio
        return <Navigate to="/home" replace />;
      }
    } catch (error) {
      console.error("Error decodificando el token:", error);
      // Si el token es inválido o ha expirado, redirigir a login
      return <Navigate to="/auth/login" replace />;
    }
  };

  return AuthComponent;
};

export default withAuthAdmin;
```

- Verifica token en localStorage
- Decodifica el token y verifica el rolId
- Permite acceso si rolId es 1 (admin) o 3 (soporte)
- Redirige a home si el rol no es válido
- Redirige a login si el token es inválido

**5.4. Layouts y Navegación**

**AuthRoutes** - Rutas de autenticación:
```13:24:frontendTiketera/frontend-tiketera/src/routes/AuthRoutes.js
const AuthRoutes = () => (
  <Routes>
    <Route path="/register" element={<RegisterPage />} />
    <Route path="/register-manual/step-1" element={<RegisterManualStep1 />} />
    <Route path="/register-manual/step-2" element={<RegisterManualStep2 />} />
    <Route path="/user" element={<UserPage />} />
    <Route path="/login" element={<LoginPage />} />
    <Route path="/forgot-password" element={<ForgotPasswordPage />} />
    <Route path="/validate-code" element={<ValidateCodePage />} />
    <Route path="/reset-password" element={<ResetPasswordPage />} />
  </Routes>
);
```

- Rutas disponibles:
  - `/auth/register` - Registro
  - `/auth/register-manual/step-1` - Registro manual paso 1
  - `/auth/register-manual/step-2` - Registro manual paso 2
  - `/auth/user` - Información del usuario
  - `/auth/login` - Login
  - `/auth/forgot-password` - Recuperación de contraseña
  - `/auth/validate-code` - Validación de código
  - `/auth/reset-password` - Restablecimiento de contraseña

**Layouts implementados:**
- `SoporteLayout.js` - Layout específico para área de soporte
- Incluye sidebar de navegación
- Organiza contenido y navegación

**Navegación:**
- Navegación programática con `useNavigate()` de React Router
- Redirección automática según permisos
- Navegación contextual según rol del usuario  

#### 6. Manejo de Estado y Servicios

**6.1. Estado de la Aplicación**

La aplicación utiliza un enfoque de estado local con hooks de React (`useState`, `useEffect`). No se utiliza un gestor de estado global como Redux, sino que cada componente gestiona su propio estado.

**Características del manejo de estado:**
- Estado local con `useState` para datos de componente
- Efectos con `useEffect` para operaciones asíncronas y side effects
- Estado compartido mediante props drilling
- Almacenamiento en `localStorage` para persistencia (tokens, configuraciones)

**Ejemplo de estado local:**
```javascript
const [data, setData] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
```

**6.2. Servicios de API**

Los servicios de API están organizados por módulos funcionales en `src/services/`. Cada servicio exporta funciones asíncronas que realizan peticiones HTTP al backend.

**Estructura de un servicio:**
```4:13:frontendTiketera/frontend-tiketera/src/services/Admin/areaService.js
const getAuthHeaders = () => {
  const token = localStorage.getItem('authToken');
  const headers = {
    'Content-Type': 'application/json',
  };
  if (token) {
    headers['Authorization'] = `Bearer ${token}`;
  }
  return headers;
};
```

**Características comunes de los servicios:**
- Lectura del token JWT desde `localStorage`
- Inclusión del token en headers de Authorization
- Manejo de errores con try-catch
- Retorno de objetos con formato `{ success, data, message }`
- Logging de errores en consola

**Servicios principales:**
- `tareasService.js` - Gestión completa de tareas (CRUD, comentarios, estados)
- `areaService.js` - CRUD de áreas
- `loginService.js` - Autenticación y login
- `categoriaService.js` - CRUD de categorías

**6.3. Manejo de Autenticación**

La autenticación se gestiona mediante JWT almacenado en `localStorage`:

**Flujo de autenticación:**
1. Usuario inicia sesión con credenciales
2. El backend devuelve un token JWT
3. El frontend almacena el token en `localStorage`
4. Cada petición incluye el token en el header `Authorization`

**Ejemplo de login:**
```1:44:frontendTiketera/frontend-tiketera/src/services/Auth/loginService.js
const API_BASE_URL = process.env.REACT_APP_API_URL;
const LOGIN_ENDPOINT = `${API_BASE_URL}auth/login`; // Endpoint para login

export const loginUser = async (credentials) => {
  try {
    console.log('API_BASE_URL:', API_BASE_URL, 'LOGIN_ENDPOINT:', LOGIN_ENDPOINT);
    const response = await fetch(LOGIN_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(credentials),
    });
    const contentType = response.headers.get('content-type') || '';
    let responseData = null;
    if (contentType.includes('application/json')) {
      responseData = await response.json().catch(() => null);
    } else {
      const text = await response.text().catch(() => '');
      responseData = text ? { message: text } : null;
    }

    if (!response.ok) {
      console.error('Error en la petición de login:', response.status, responseData);
      return { success: false, message: (responseData && (responseData.message || responseData.error)) || 'Error al iniciar sesión. Verifique sus credenciales.' };
    }
    
    // Asumiendo que el token principal viene en responseData.token
    if (responseData && responseData.token) {
      localStorage.setItem('authToken', responseData.token); // Almacenar el token principal
      // Podrías querer almacenar más información del usuario si la API la devuelve aquí
      // localStorage.setItem('userData', JSON.stringify(responseData.user)); 
      return { success: true, data: responseData };
    } else {
      console.error('Token no encontrado en la respuesta de login exitoso');
      // Esto sería un caso inesperado si la respuesta es ok pero no hay token
      return { success: false, message: 'Respuesta inesperada del servidor.' }; 
    }

  } catch (error) {
    console.error('Error de conexión o al procesar la solicitud de login:', error);
    return { success: false, message: 'Error de conexión o al procesar la solicitud.' };
  }
};
```

**6.4. Manejo de Errores**

Todas las funciones de servicio implementan manejo de errores consistente:

**Patrón de manejo de errores:**
- Try-catch para capturar errores de red
- Validación de respuesta HTTP con `response.ok`
- Mensajes de error descriptivos
- Logging de errores para debugging
- Retorno de objetos estandarizados

**Formato de respuesta estándar:**
```javascript
{
  success: boolean,    // true si la operación fue exitosa
  data: object | null, // Datos de respuesta si exitosa
  message: string      // Mensaje de error si falló
}
```

---

#### 7. Componentes Principales

**7.1. Componentes Reutilizables**

Los componentes reutilizables se encuentran en `src/components/` y siguen el principio DRY (Don't Repeat Yourself).

**Componentes principales:**

**Tablas y Formularios:**
- `ReusableTable.js` - Tabla genérica con paginación
  - Soporte para columnas configurables
  - Paginación personalizable (15, 30, 100 items por página)
  - Formatters personalizados para renderizado de datos
  - Renderizado de acciones personalizadas

```4:28:frontendTiketera/frontend-tiketera/src/components/ReusableTable.js
const ReusableTable = ({ data, columns, actionRender }) => {
  const [currentPage, setCurrentPage] = useState(1);
  const [itemsPerPage, setItemsPerPage] = useState(15);

  // Reset page to 1 when data changes (e.g., after a search)
  useEffect(() => {
    setCurrentPage(1);
  }, [data]);

  const indexOfLastItem = currentPage * itemsPerPage;
  const indexOfFirstItem = indexOfLastItem - itemsPerPage;
  const currentItems = data.slice(indexOfFirstItem, indexOfLastItem);
  const totalPages = Math.ceil(data.length / itemsPerPage);

  const handlePageChange = (newPage) => {
    if (newPage > 0 && newPage <= totalPages) {
      setCurrentPage(newPage);
    }
  };

  const handleItemsPerPageChange = (e) => {
    setItemsPerPage(Number(e.target.value));
    setCurrentPage(1); // Reset to first page on size change
  };
```

- `ReusableForm.js` - Formulario reutilizable para CRUD
- `ReusableSearchBar.js` - Barra de búsqueda con filtrado
- `Modal.js` - Modal genérico para dialogs

**Botones de Acción:**
- `CreateButton.js` - Botón de creación
- `EditButton.js` - Botón de edición
- `DeleteButton.js` - Botón de eliminación
- `ViewButton.js` - Botón de visualización
- `ComentarioButton.js` - Botón para comentarios
- `EvidenciaButton.js` - Botón para evidencias
- `CalificarTareaButton.js` - Botón para calificar
- `CambiarAreaButton.js` - Botón para cambiar área
- `CambiarCategoriaButton.js` - Botón para cambiar categoría
- `PrioridadButton.js` - Botón de prioridad
- `GestionarPermisosModal.js` - Modal para gestión de permisos

**Navegación:**
- `Sidebar.js` - Barra lateral de navegación
  - Decodificación de JWT para mostrar nombre de usuario
  - Links dinámicos según contexto
  - Botón de logout
  - Estado colapsable

```6:22:frontendTiketera/frontend-tiketera/src/components/Sidebar.js
const Sidebar = ({ links = [], onLogout }) => {
  const location = useLocation();
  const navigate = useNavigate();
  const [isOpen, setIsOpen] = useState(false);

  let displayName = '';
  try {
    const token = localStorage.getItem('authToken');
    if (token) {
      const decoded = jwtDecode(token);
      // En el token el nombre viene como "unique_name"
      displayName = decoded?.unique_name || '';
    }
  } catch (e) {
    // Ignorar errores de decodificación
  }
```

**7.2. Componentes de Páginas**

Las páginas se organizan por funcionalidad en `src/pages/`:

**Páginas de Administración (`Admin/`):**
- `AdminPanel.js` - Panel principal con enlaces a módulos administrativos
- `AreaPage.js` - Gestión de áreas (CRUD)
- `CategoriaPage.js` - Gestión de categorías
- `EstadisticasPage.js` - Visualización de estadísticas
- `ParametrosPage.js` - Configuración de parámetros
- `PermisosPage.js` - Gestión de permisos
- `RolPage.js` - Gestión de roles
- `AdministrarUsuariosPage.js` - Gestión de usuarios

**Páginas de Autenticación (`Auth/`):**
- `LoginPage.js` - Login de usuarios
- `RegisterPage.js` - Registro de usuarios
- `forgotPasswordPage.js` - Recuperación de contraseña
- `ChangePasswordPage.js` - Cambio de contraseña
- `UserPage.js` - Perfil de usuario

**Páginas de Tareas (`tasks/`):**
- `CrearTareaPage.jsx` - Formulario de creación de tareas
- `VerTareasPage.js` - Visualización de tareas

**Páginas principales:**
- `HomePage.js` - Dashboard principal
- `SoportePage.js` - Interfaz de soporte técnico
- `TareasCompletarPage.js` - Tareas pendientes de completar
- `TareasCalificacionPage.js` - Tareas pendientes de calificar

**7.3. Estilos y CSS**

**Estructura de estilos:**
- Estilos globales en `index.css` y `App.css`
- Estilos de componentes en `src/components/styles/`
- Estilos de páginas en carpetas individuales
- Estilos específicos: `adminpanel.css`, `sidebar.css`, `components.css`

**Archivos de estilos:**
```
src/
├── components/styles/
│   ├── components.css
│   ├── GestionarPermisosModal.css
│   ├── ReusableSearchBar.css
│   └── sidebar.css
├── pages/
│   ├── Admin/styles/
│   │   └── adminpanel.css
│   ├── tasks/
│   │   └── CrearTareaPage.css
│   └── styles/
│       └── FormPageStyles.css
```

**Características de estilos:**
- CSS modular por componente
- Diseño responsivo
- Uso de variables CSS para colores y espaciado
- Estilos compartidos para componentes similares

---

#### 8. Integración con Backend

**8.1. Configuración de API**

La URL base del API se configura mediante la variable de entorno `REACT_APP_API_URL`:

```env
REACT_APP_API_URL=http://localhost:5164/api/
```

**Configuración por ambiente:**
- Desarrollo: `http://localhost:5164/api/`
- Producción: Se configura según el servidor de producción

**8.2. Servicios HTTP**

Los servicios utilizan la Fetch API nativa de JavaScript para comunicación HTTP:

**Funciones comunes de servicios:**
- Inclusión automática del token JWT en headers
- Manejo de FormData para envío de archivos
- Retorno de objetos con formato estándar
- Manejo de errores HTTP

**Ejemplo de servicio completo (Tareas):**
```1:111:frontendTiketera/frontend-tiketera/src/services/tareasService.js
const API_BASE_URL = process.env.REACT_APP_API_URL;
const TAREAS_ENDPOINT = `${API_BASE_URL}tareas`;

// Obtener tarea por ID (GET /api/tareas/{id})
export const getTareaById = async (tareaId) => {
  try {
    const token = localStorage.getItem('authToken');
    if (!token) {
      return { success: false, message: 'Token no encontrado. Inicie sesión.' };
    }

    const baseUrl = API_BASE_URL || 'http://localhost:5164/api/';
    const url = `${baseUrl}tareas/${tareaId}`;

    const response = await fetch(url, {
      method: 'GET',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json',
      },
    });

    if (!response.ok) {
      const errorData = await response.json().catch(() => ({ message: response.statusText }));
      return { success: false, message: errorData.message || 'Error al obtener la tarea.' };
    }

    const data = await response.json();
    return { success: true, data };
  } catch (error) {
    console.error('Error al obtener la tarea por ID:', error);
    return { success: false, message: 'Error de conexión o al procesar la solicitud.' };
  }
};

export const crearTarea = async (tareaData) => {
  try {
    const token = localStorage.getItem('authToken');
    if (!token) {
      console.error('Token no encontrado.');
      return { success: false, message: 'Token no encontrado. Por favor, inicie sesión.' };
    }

    // Crear FormData para enviar archivos
    const formData = new FormData();
    
    // Agregar campos del formulario
    formData.append('areaId', tareaData.areaId);
    formData.append('categoriaId', tareaData.categoriaId);
    if (tareaData.subcategoriaId) {
      formData.append('subcategoriaId', tareaData.subcategoriaId);
    }
    if (tareaData.sedeId) {
      formData.append('sedeId', tareaData.sedeId);
    }
    if (tareaData.servicioId) {
      formData.append('servicioId', tareaData.servicioId);
    }
    formData.append('observaciones', tareaData.observaciones);

    // Agregar archivos
    if (tareaData.documentos && tareaData.documentos.length > 0) {
      for (let i = 0; i < tareaData.documentos.length; i++) {
        formData.append('documentos', tareaData.documentos[i]);
      }
    }

    // Debug: mostrar qué se está enviando
    console.log('Payload enviado:', tareaData);
    console.log('FormData creado:');
    for (let [key, value] of formData.entries()) {
      console.log(`${key}:`, value);
    }

    const response = await fetch(TAREAS_ENDPOINT, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${token}`,
        // 'Content-Type': 'multipart/form-data' // No es necesario establecerlo manualmente con FormData
      },
      body: formData,
    });

    if (!response.ok) {
      const errorData = await response.json().catch(() => ({ message: response.statusText }));
      console.error('Error en la petición de creación de tarea:', response.status, errorData);
      console.error('Detalles del error:', errorData.errors);
      
      // Intentamos obtener un mensaje de error más específico del backend
      let specificMessage = 'Error al crear la tarea.';
      if (errorData.errors) {
        // Mostrar todos los errores de validación
        const errorMessages = Object.entries(errorData.errors).map(([field, messages]) => 
          `${field}: ${Array.isArray(messages) ? messages.join(', ') : messages}`
        );
        specificMessage = errorMessages.join('; ');
      } else if (errorData.message) {
        specificMessage = errorData.message;
      }
      
      return { success: false, message: specificMessage };
    }

    const responseData = await response.json();
    return { success: true, data: responseData };

  } catch (error) {
    console.error('Error al crear la tarea:', error);
    return { success: false, message: 'Error de conexión o al procesar la solicitud.' };
  }
};
```

**Características especiales:**
- Soporte para FormData para envío de archivos
- Multipart/form-data para subida de documentos
- Validación de errores de backend detallada
- Manejo de respuestas 204 No Content

**8.3. Manejo de Tokens JWT**

**Lectura del token:**
```javascript
const token = localStorage.getItem('authToken');
```

**Inclusión en headers:**
```javascript
headers: {
  'Authorization': `Bearer ${token}`,
  'Content-Type': 'application/json',
}
```

**Decodificación del token:**
```javascript
import { jwtDecode } from 'jwt-decode';
const decoded = jwtDecode(token);
const rolId = decoded.rolId;
const userName = decoded.unique_name;
```

**8.4. Manejo de Respuestas y Errores**

**Patrón estándar de respuesta:**
```javascript
{
  success: true/false,
  data: object | null,
  message: "mensaje descriptivo"
}
```

**Manejo de errores HTTP:**
- Validación con `response.ok`
- Captura de errores de red con try-catch
- Mensajes de error descriptivos para el usuario
- Logging de errores para debugging

**8.5. Documentación de API (Swagger / OpenAPI)**
- Habilitación en desarrollo: `app.MapOpenApi()` y paquete `Microsoft.AspNetCore.OpenApi`  
- Recomendación producción: proteger Swagger detrás de autenticación o por IP/rol  
- Versionado: prefijar rutas (`/api/v1/...`) y mantener contrato en OpenAPI  
- Export: publicar especificación OpenAPI para QA/consumidores  

---

15.4. Health Checks (Sugerido)  
- Revisar conectividad a MySQL (ping/consulta ligera)  
- Verificar Google Drive (llamada de diagnóstico ya implementada en `TareaService`)  
- Probar SMTP con health endpoint opcional  
- Exponer endpoint `/health` para monitoreo externo  

15.5. Destinos de Logging  
- Archivo local con rotación (servidor on‑prem)  
- Centralización (ELK, Seq, Application Insights)  
- Retención: definir política (30‑90 días) y límites de tamaño  

---

14.5. Cabeceras de Seguridad y Rate Limiting  
- Forzar HTTPS (`app.UseHttpsRedirection`) y HSTS  
- Cabeceras recomendadas:  
  - `X-Content-Type-Options: nosniff`  
  - `X-Frame-Options: DENY`  
  - `Content-Security-Policy` (ajustada a recursos requeridos)  
  - `Referrer-Policy: no-referrer`  
- Rate limiting: aplicar límites a `auth/login` y endpoints de alta frecuencia  
- Sanitización: validar y sanear entrada de usuarios (evitar XSS/SQLi)  

---

16.4. Testing E2E (Frontend)  
- Herramienta sugerida: Cypress o Playwright  
- Casos mínimos:  
  - Login → navegación a páginas protegidas  
  - Creación de tarea con adjuntos → verificación en listado  
  - Flujo de calificación de tarea cerrada  
  - Restricciones por rol (admin/soporte/usuario)  
- Ejecución en CI con modo headless  

---

12.5. Backups y Rollback (Base de Datos)  
- Backup previo a migraciones en producción  
- Restauración probada periódicamente (DR drills)  
- Estrategia de rollback: `dotnet ef database update <migration_anterior>`  
- Scripts documentados por fecha/versión/autor  

---

17.5. Docker y Reverse Proxy  
- Dockerfile (multi‑stage) sugerido:
```dockerfile
# build
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish backendTiketera/backendTiketera.csproj -c Release -o /app

# runtime
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "backendTiketera.dll"]
```
- Nginx (SPA + API) ejemplo:
```nginx
server {
  listen 80;
  server_name tiketera.example.com;

  # SPA frontend
  location / {
    root /var/www/frontend/build;
    try_files $uri /index.html;
  }

  # API backend (proxy)
  location /api/ {
    proxy_pass http://backend:8080/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

17.6. CI/CD (Sugerido)  
- Pipeline: build → tests (unit/integration/E2E) → publish → migraciones → despliegue  
- Gates: pruebas deben pasar, métricas mínimas de cobertura  
- Variables protegidas para secrets (JWT, SMTP, DB, GoogleDrive)  
- Paso de migraciones: `dotnet ef database update` antes de levantar servicio  

---

19. Estándares de Código (Sugerido)  
- Backend: reglas de Analyzers/Sonar, evitar `async void`, validar `nullables`, early returns  
- Frontend: ESLint/Prettier, componentes funcionales, evitar estados globales innecesarios  
- PRs: plantilla con checklist (tests, documentación, migraciones)  
- Branching: GitFlow o trunk‑based, convenciones de nombres (`feature/`, `fix/`, `hotfix/`)  

---

E. Anexo – Diagrama ER  
- Incluir diagrama actualizado con entidades y relaciones (Usuario, InfoPersonal, Tarea, TareaComentario, TareaCalificacion, Area, Categoria, Subcategoria, Parametro/DetaParametros, SedeDepartamento)  
- Enlace al archivo o imagen en repositorio (por agregar)  

---

### BACKEND (ASP.NET Core)

#### 1. Introducción al Backend

**1.1. Visión General**

El backend de Tiketera es una API REST desarrollada con ASP.NET Core 9.0 que proporciona servicios para la gestión integral de tickets y tareas técnicas. La aplicación implementa una arquitectura en capas siguiendo principios SOLID y buenas prácticas de desarrollo.

**Características principales:**
- API RESTful con OpenAPI/Swagger
- Autenticación JWT basada en tokens
- Integración con Google Drive para almacenamiento de archivos
- Sistema de notificaciones por email
- Control de acceso basado en roles y permisos
- Entity Framework Core para ORM
- MySQL como base de datos

**Funcionalidades principales:**
- Gestión de usuarios, roles y permisos
- Gestión de tickets/tareas (CRUD completo)
- Sistema de comentarios y evidencias
- Calificación de tareas
- Estadísticas y reportes
- Integración con servicios externos (Google Drive, Email)

**1.2. Arquitectura del Sistema**

La aplicación sigue una arquitectura en capas con separación clara de responsabilidades.

**Capas implementadas:**
1. Presentation Layer (Controllers) - Endpoints HTTP
2. Business Logic Layer (Services) - Lógica de negocio
3. Data Access Layer (Repositories) - Acceso a datos
4. Infrastructure Layer - EF Core y configuraciones

**1.3. Patrones de Diseño**

- Repository Pattern - Abstrae acceso a datos
- Service Pattern - Encapsula lógica de negocio
- DTO Pattern - Transferencia de datos
- Dependency Injection - Inversión de control
- Strategy Pattern - Autorización

**1.4. Tecnologías Utilizadas**

| Componente | Versión |
|------------|---------|
| ASP.NET Core | 9.0 |
| Entity Framework Core | 8.0.13 |
| MySQL (Pomelo) | 8.0.3 |
| JWT Bearer | 9.0.5 |
| BCrypt.Net | 4.0.3 |

#### 2. Requisitos y Configuración del Entorno

**2.1. Requisitos del Sistema**

- .NET 9.0 SDK o superior
- MySQL Server 8.0 o superior
- Visual Studio 2022 o VS Code

**2.2. Instalación de .NET SDK 9.0**

```bash
# Verificar instalación
dotnet --version

# Instalar herramientas EF Core
dotnet tool install --global dotnet-ef
```

**2.3. Configuración de Base de Datos (MySQL)**

```sql
CREATE DATABASE appticketera CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON appticketera.* TO 'appuser'@'localhost';
```

**2.4. Variables de Entorno y appsettings.json**

**ConnectionString:**
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=appticketera;User=root;Password=;"
}
```

**JWT Settings:**
```json
"JwtSettings": {
  "Key": "CLAVE_SECRETA_LARGA",
  "Issuer": "tu-aplicacion-issuer",
  "Audience": "tu-aplicacion-audience",
  "DurationInMinutes": "60"
}
```  

#### 3. Estructura del Proyecto

```
backendTiketera/
├── Controllers/          # API Endpoints
│   ├── Admin/           # Controladores administrativos
│   └── Auth/            # Autenticación
├── Data/                # AppDbContext
├── DTOs/                # Objetos de transferencia
├── Models/              # Entidades de dominio
├── Repositories/        # Acceso a datos
├── Services/            # Lógica de negocio
├── Authorization/       # Handlers de autorización
├── Migrations/          # Migraciones EF Core
└── Scripts/             # Scripts SQL
```

**3.1. Controllers** - Controladores HTTP con endpoints REST
**3.2. Services** - Lógica de negocio y validaciones
**3.3. Repositories** - Acceso a base de datos con Repository Pattern
**3.4. DTOs** - Request y Response DTOs
**3.5. Models** - Entidades de dominio
**3.6. Data** - AppDbContext y configuración EF Core
**3.7. Authorization** - Políticas y handlers personalizados
**3.8. Scripts** - SQL y documentación  

#### 4. Configuración de la Aplicación

**4.1. Configuración de CORS**

```36:46:backendTiketera/backendTiketera/Program.cs
// Configurar CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll",
        policy =>
        {
            policy.AllowAnyOrigin()
                  .AllowAnyHeader()
                  .AllowAnyMethod();
        });
});
```

**4.2. Configuración de Autenticación JWT**

```54:72:backendTiketera/backendTiketera/Program.cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["JwtSettings:Issuer"],
        ValidAudience = builder.Configuration["JwtSettings:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(builder.Configuration["JwtSettings:Key"]!))
    };
});
```

**4.3. Inyección de Dependencias**

```82:88:backendTiketera/backendTiketera/Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseMySql(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        ServerVersion.AutoDetect(builder.Configuration.GetConnectionString("DefaultConnection"))
    )
);
```  

#### 5. Modelo de Datos

**5.1. AppDbContext**

```7:12:backendTiketera/backendTiketera/Data/AppDbContext.cs
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }
```

**DbSets:** Parametro, Area, Categoria, Usuario, Tarea, TareaComentario, etc.

**5.2. Entidades Principales**

- **Administrativas:** Area, Categoria, Rol, Permisos, Parametro
- **Tareas:** Tarea, TareaComentario, TareaDocumento, TareaCalificacion
- **Usuarios:** Usuario, InfoPersonal

**5.3. Relaciones entre Entidades**

Configuración con Fluent API en `OnModelCreating`

**5.4. Migraciones**

```bash
dotnet ef migrations add NombreMigracion
dotnet ef database update
```  

#### 6. Capa de Repositorios

**6.1. Patrón Repository**

El patrón Repository abstrae el acceso a datos y proporciona una interfaz consistente para operaciones con la base de datos. Cada entidad tiene su propio repositorio.

**6.2. Repositorios Implementados**

Repositorios principales:
- `TareaRepository` - Gestión de tareas
- `AreaRepository` - Gestión de áreas
- `CategoriaRepository` - Gestión de categorías
- `UsuarioRepository` - Gestión de usuarios
- `DetaParametrosRepository` - Detalles de parámetros

**6.3. Métodos Comunes**

Métodos típicos en todos los repositorios:
- `AddAsync()` - Agregar entidad
- `GetByIdAsync()` - Obtener por ID
- `GetAllAsync()` - Obtener todos
- `UpdateAsync()` - Actualizar
- `DeleteAsync()` - Eliminar

**Ejemplo TareaRepository:**

```12:66:backendTiketera/backendTiketera/Repositories/Admin/Tarea/TareaRepository.cs
public class TareaRepository : ITareaRepository
{
    private readonly AppDbContext _context;

    public TareaRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<Models.Admin.Tarea> AddAsync(Models.Admin.Tarea tarea)
    {
        await _context.Tareas.AddAsync(tarea);
        await _context.SaveChangesAsync();
        return tarea;
    }

    public async Task<TareaComentario> AddComentarioAsync(TareaComentario comentario)
    {
        await _context.TareaComentarios.AddAsync(comentario);
        await _context.SaveChangesAsync();
        return comentario;
    }

    public async Task<TareaDocumento> AddDocumentoAsync(TareaDocumento documento)
    {
        await _context.TareaDocumentos.AddAsync(documento);
        await _context.SaveChangesAsync();
        return documento;
    }

    public async Task<Tarea_TareaComentario> AddTareaComentarioLinkAsync(Tarea_TareaComentario vinculo)
    {
        await _context.Tarea_TareaComentarios.AddAsync(vinculo);
        await _context.SaveChangesAsync();
        return vinculo;
    }

    public async Task<TareaCalificacion> AddCalificacionAsync(TareaCalificacion calificacion)
    {
        await _context.TareaCalificaciones.AddAsync(calificacion);
        await _context.SaveChangesAsync();
        return calificacion;
    }

    public async Task<Models.Admin.Tarea?> GetByIdAsync(int id)
    {
        return await _context.Tareas
                             .Include(t => t.Categoria)
                             .Include(t => t.Subcategoria)
                             .Include(t => t.Sede)
                             .Include(t => t.TareaCalificacion)
                             // .Include(t => t.Estado) // Si tienes la navegación y la quieres cargar
                             // .Include(t => t.Prioridad) // Si tienes la navegación y la quieres cargar
                             .FirstOrDefaultAsync(t => t.id_tarea == id);
    }
```

**6.4. Acceso a Base de Datos**

Uso de Entity Framework Core:
- `_context` para acceso a DbContext
- `Include()` para carga de relaciones
- `Where()` para filtros
- `ToListAsync()` para operaciones asíncronas

---

#### 7. Capa de Servicios

**7.1. Servicios Implementados**

Servicios principales:
- `TareaService` - Lógica completa de tareas
- `GoogleDriveService` - Integración con Google Drive
- `TareaEmailService` - Notificaciones por email
- `AreaService`, `CategoriaService` - Servicios administrativos
- `UsuarioService` - Gestión de usuarios

**7.2. Lógica de Negocio**

Ejemplo: TareaService con lógica compleja:

```29:74:backendTiketera/backendTiketera/Services/Admin/Tarea/TareaService.cs
public class TareaService : ITareaService
{
    private readonly ITareaRepository _tareaRepository;
    private readonly IUsuarioRepository _usuarioRepository;
    private readonly IDetaParametrosRepository _detaParametrosRepository;
    private readonly IAreaRepository _areaRepository; 
    private readonly ISedeDepartamentoRepository _sedeDepartamentoRepository; // Agregado para obtener nombre del servicio
    private readonly ICategoriaRepository _categoriaRepository; // Agregado para validar categoría
    private readonly IEmailService _emailService;
    private readonly ITareaEmailService _tareaEmailService; // Nuevo servicio de email
    private readonly IWebHostEnvironment _env;
    private readonly IConfiguration _configuration;
    private readonly AppDbContext _context; // Para transacciones
    private readonly IGoogleDriveService _googleDriveService; // Nuevo servicio de Google Drive

    // Valores de configuración (ejemplos, mover a appsettings.json)
    private const long MAX_FILE_SIZE_BYTES = 100 * 1024 * 1024; // 100MB
    private readonly string[] ALLOWED_EXTENSIONS = { ".pdf", ".jpg", ".jpeg", ".png", ".doc", ".docx", ".xls", ".xlsx", ".txt", ".zip", ".rar" };

    public TareaService(
        ITareaRepository tareaRepository,
        IUsuarioRepository usuarioRepository,
        IDetaParametrosRepository detaParametrosRepository,
        IAreaRepository areaRepository, // Agregado
        ISedeDepartamentoRepository sedeDepartamentoRepository, // Agregado para obtener nombre del servicio
        ICategoriaRepository categoriaRepository, // Agregado para validar categoría
        IEmailService emailService,
        ITareaEmailService tareaEmailService, // Nuevo servicio de email
        IWebHostEnvironment env,
        IConfiguration configuration,
        AppDbContext context,
        IGoogleDriveService googleDriveService) // Nuevo servicio de Google Drive
    {
        _tareaRepository = tareaRepository;
        _usuarioRepository = usuarioRepository;
        _detaParametrosRepository = detaParametrosRepository;
        _areaRepository = areaRepository; 
        _sedeDepartamentoRepository = sedeDepartamentoRepository; // Agregado para obtener nombre del servicio
        _categoriaRepository = categoriaRepository; // Agregado para validar categoría
        _emailService = emailService;
        _tareaEmailService = tareaEmailService; // Nuevo servicio de email
        _env = env;
        _configuration = configuration;
        _context = context;
        _googleDriveService = googleDriveService; // Nuevo servicio de Google Drive
    }
```

**7.3. Validaciones**

Validaciones implementadas:
- Verificación de existencia de entidades
- Validación de permisos por rol
- Validación de transiciones de estado
- Validación de calificaciones (1-5)
- Validación de archivos (tipo, tamaño)

**7.4. Integración con Repositorios**

Los servicios coordinan múltiples repositorios para operaciones complejas:
- Transacciones para operaciones atómicas
- Múltiples entidades en una sola operación
- Integración con servicios externos (Google Drive, Email)

---

#### 8. Controladores y Endpoints

**8.1. Controladores Administrativos**

Principal: `TareasController` - Gestión completa de tareas

```14:24:backendTiketera/backendTiketera/Controllers/Admin/TareasController.cs
[ApiController]
[Route("api/tareas")]
public class TareasController : ControllerBase
{
    private readonly ITareaService _tareaService;

    public TareasController(ITareaService tareaService)
    {
        _tareaService = tareaService;
    }
```

**Otros controladores:**
- `AreaController` - CRUD de áreas
- `CategoriaController` - CRUD de categorías
- `UsuarioAdminController` - Gestión de usuarios
- `EstadisticasTareasController` - Estadísticas

**8.2. Controladores de Autenticación**

- `UsuarioController` - Login y registro
- `InfoPersonalController` - Información personal

**8.3. Documentación de Endpoints**

Endpoints principales en `api/tareas`:
- `GET /api/tareas` - Listar tareas
- `POST /api/tareas` - Crear tarea
- `GET /api/tareas/{id}` - Obtener tarea
- `PUT /api/tareas/{id}/estado` - Cambiar estado
- `POST /api/tareas/comentario` - Agregar comentario
- `GET /api/tareas/{id}/comentarios` - Obtener comentarios

**8.4. Códigos de Respuesta HTTP**

- 200 OK - Operación exitosa
- 201 Created - Creación exitosa
- 400 Bad Request - Solicitud inválida
- 401 Unauthorized - No autenticado
- 403 Forbidden - Sin permisos
- 404 Not Found - Recurso no encontrado
- 500 Internal Server Error - Error del servidor

**8.5. Documentación de API (Swagger / OpenAPI)**
- Habilitación en desarrollo: `app.MapOpenApi()` y paquete `Microsoft.AspNetCore.OpenApi`  
- Recomendación producción: proteger Swagger detrás de autenticación o por IP/rol  
- Versionado: prefijar rutas (`/api/v1/...`) y mantener contrato en OpenAPI  
- Export: publicar especificación OpenAPI para QA/consumidores  

---

15.4. Health Checks (Sugerido)  
- Revisar conectividad a MySQL (ping/consulta ligera)  
- Verificar Google Drive (llamada de diagnóstico ya implementada en `TareaService`)  
- Probar SMTP con health endpoint opcional  
- Exponer endpoint `/health` para monitoreo externo  

15.5. Destinos de Logging  
- Archivo local con rotación (servidor on‑prem)  
- Centralización (ELK, Seq, Application Insights)  
- Retención: definir política (30‑90 días) y límites de tamaño  

---

14.5. Cabeceras de Seguridad y Rate Limiting  
- Forzar HTTPS (`app.UseHttpsRedirection`) y HSTS  
- Cabeceras recomendadas:  
  - `X-Content-Type-Options: nosniff`  
  - `X-Frame-Options: DENY`  
  - `Content-Security-Policy` (ajustada a recursos requeridos)  
  - `Referrer-Policy: no-referrer`  
- Rate limiting: aplicar límites a `auth/login` y endpoints de alta frecuencia  
- Sanitización: validar y sanear entrada de usuarios (evitar XSS/SQLi)  

---

16.4. Testing E2E (Frontend)  
- Herramienta sugerida: Cypress o Playwright  
- Casos mínimos:  
  - Login → navegación a páginas protegidas  
  - Creación de tarea con adjuntos → verificación en listado  
  - Flujo de calificación de tarea cerrada  
  - Restricciones por rol (admin/soporte/usuario)  
- Ejecución en CI con modo headless  

---

12.5. Backups y Rollback (Base de Datos)  
- Backup previo a migraciones en producción  
- Restauración probada periódicamente (DR drills)  
- Estrategia de rollback: `dotnet ef database update <migration_anterior>`  
- Scripts documentados por fecha/versión/autor  

---

17.5. Docker y Reverse Proxy  
- Dockerfile (multi‑stage) sugerido:
```dockerfile
# build
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish backendTiketera/backendTiketera.csproj -c Release -o /app

# runtime
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "backendTiketera.dll"]
```
- Nginx (SPA + API) ejemplo:
```nginx
server {
  listen 80;
  server_name tiketera.example.com;

  # SPA frontend
  location / {
    root /var/www/frontend/build;
    try_files $uri /index.html;
  }

  # API backend (proxy)
  location /api/ {
    proxy_pass http://backend:8080/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

17.6. CI/CD (Sugerido)  
- Pipeline: build → tests (unit/integration/E2E) → publish → migraciones → despliegue  
- Gates: pruebas deben pasar, métricas mínimas de cobertura  
- Variables protegidas para secrets (JWT, SMTP, DB, GoogleDrive)  
- Paso de migraciones: `dotnet ef database update` antes de levantar servicio  

---

19. Estándares de Código (Sugerido)  
- Backend: reglas de Analyzers/Sonar, evitar `async void`, validar `nullables`, early returns  
- Frontend: ESLint/Prettier, componentes funcionales, evitar estados globales innecesarios  
- PRs: plantilla con checklist (tests, documentación, migraciones)  
- Branching: GitFlow o trunk‑based, convenciones de nombres (`feature/`, `fix/`, `hotfix/`)  

---

E. Anexo – Diagrama ER  
- Incluir diagrama actualizado con entidades y relaciones (Usuario, InfoPersonal, Tarea, TareaComentario, TareaCalificacion, Area, Categoria, Subcategoria, Parametro/DetaParametros, SedeDepartamento)  
- Enlace al archivo o imagen en repositorio (por agregar)  

---

#### 9. Autenticación y Autorización

**9.1. Sistema JWT**

Autenticación mediante JSON Web Tokens. El token se incluye en el header `Authorization: Bearer {token}`.

**9.2. Configuración de Tokens**

Tokens contienen información del usuario:
- `userId` - ID del usuario
- `rolId` - Rol del usuario
- `areaId` - Área del usuario
- Expiración: 60 minutos (configurable)

**9.3. Políticas de Autorización**

Política `EsAdministrador`:
- Requiere rol 1 (admin) o rol 3 (soporte)
- Implementada con `EsAdministradorRequirement`

**9.4. Handlers de Autorización**

`EsAdministradorHandler` - Verifica el rol del usuario en el token.

---

#### 10. Módulos Principales

**10.1. Gestión de Tareas** ⭐ Módulo Principal

El módulo de tareas es el más complejo e incluye:

**Funcionalidades:**
- CRUD completo de tareas
- Asignación de responsables
- Cambio de estado y prioridad
- Sistema de comentarios con notificaciones
- Calificación de tareas (1-5)
- Subida de documentos a Google Drive
- Evidencias multimedia
- Emails automáticos (notificaciones, asignaciones)
- Estadísticas y reportes en Excel
- Comentarios "no leídos"

**Flujo de una Tarea:**
1. Usuario crea tarea → Estado 12 (Pendiente)
2. Admin asigna responsable → Notificación email
3. Responsable trabaja → Comentarios y evidencias
4. Responsable cambia estado → Notificación
5. Usuario califica → Estado 10 (Finalizado)

**Entidades relacionadas:**
- `Tarea` - Entidad principal
- `TareaComentario` - Comentarios
- `TareaDocumento` - Documentos en Google Drive
- `TareaCalificacion` - Calificación del servicio

**Modelo de Tarea:**

```8:68:backendTiketera/backendTiketera/Models/Admin/Tarea.cs
public class Tarea
{
    [Key]
    public int id_tarea { get; set; }

    public int? tareaDocumento_id { get; set; } // FK al primer documento principal (opcional)

    public int usuarioCliente_id { get; set; }

    public int? usuarioResponsable_id { get; set; }

    public int area_id { get; set; }
    [ForeignKey("area_id")]
    public Area Area { get; set; } = null!;

    public int? categoria_id { get; set; }
    [ForeignKey("categoria_id")]
    public Categoria? Categoria { get; set; } = null!;

    public int? subcategoria_id { get; set; }
    [ForeignKey("subcategoria_id")]
    public Subcategoria? Subcategoria { get; set; }

    public required string observaciones { get; set; }

    public int estado_id { get; set; }

    [ForeignKey("estado_id")]
    public DetaParametros Estado { get; set; } = null!;

    public int? prioridad_id { get; set; }

    public int? sede_id { get; set; }
    [ForeignKey("sede_id")]
    public DetaParametros? Sede { get; set; }

    public int? servicio_id { get; set; }

    public DateTime fechaCreacion { get; set; }
    public int usuarioCreacion { get; set; }
    public DateTime? fechaEdicion { get; set; }
    public int? usuarioEdicion { get; set; }

    [Column("cargo_usuario_cliente")]
    public string? CargoUsuarioCliente { get; set; } // Cargo del usuario que crea la tarea

    [Column("urlevidencia")]
    public string? UrlEvidencia { get; set; } // URL de la evidencia subida por administradores o soporte técnico

    public ICollection<Tarea_TareaComentario> Tarea_TareaComentarios { get; set; } = new List<Tarea_TareaComentario>();
    public TareaCalificacion? TareaCalificacion { get; set; }
}
```

**DTO de Lectura:**

```5:31:backendTiketera/backendTiketera/DTOs/Admin/Tarea/TareaReadDto.cs
public class TareaReadDto
{
    public int IdTarea { get; set; }
    public string Observaciones { get; set; } = string.Empty;
    public int EstadoId { get; set; }
    public string EstadoNombre { get; set; } = string.Empty;
    public string PrioridadNombre { get; set; } = string.Empty;
    public DateTime FechaCreacion { get; set; }
    public string UsuarioCreadorNombre { get; set; } = string.Empty;
    public DateTime? FechaEdicion { get; set; }
    public int? UsuarioEdicion { get; set; }
    public string AreaNombre { get; set; } = string.Empty;
    public int? CategoriaId { get; set; }
    public int? SubcategoriaId { get; set; }
    public string SedeNombre { get; set; } = string.Empty;
    public int? Calificacion { get; set; }
    public int? CalificacionId { get; set; }
    public string? ComentarioCalificacion { get; set; }
    public string? CalificadoPorNombre { get; set; }
    public string RutaDocumento { get; set; } = string.Empty;
    public string CategoriaNombre { get; set; } = string.Empty;
    public string SubcategoriaNombre { get; set; } = string.Empty;
    public string UsuarioResponsableNombre { get; set; } = string.Empty;
    public string? CargoUsuarioCliente { get; set; } // Cargo del usuario que creó la tarea
    public string? ServicioNombre { get; set; } // Nombre del servicio (SedeDepartamento)
    public string? UrlEvidencia { get; set; } // URL de la evidencia subida por administradores o soporte técnico
}
```

**Endpoints Principales:**
- `POST /api/tareas` - Crear tarea con documentos
- `GET /api/tareas/{id}` - Obtener tarea por ID
- `GET /api/tareas/usuario/{usuarioId}` - Tareas del usuario
- `GET /api/tareas/area/{areaId}` - Tareas del área
- `GET /api/tareas/responsable/{responsableId}` - Tareas asignadas
- `PUT /api/tareas/{id}/estado` - Cambiar estado
- `PUT /api/tareas/{id}/prioridad` - Cambiar prioridad
- `PUT /api/tareas/{id}/area` - Cambiar área
- `PUT /api/tareas/{id}/categoria` - Cambiar categoría
- `POST /api/tareas/comentario` - Agregar comentario
- `GET /api/tareas/{id}/comentarios` - Obtener comentarios
- `PUT /api/tareas/{id}/calificacion` - Calificar tarea
- `POST /api/tareas/{id}/evidencia` - Subir evidencia

---

**10.2. Gestión de Áreas**

Áreas organizacionales del sistema (ej: TI, RRHH, Finanzas).

**Modelo:**

```6:18:backendTiketera/backendTiketera/Models/Admin/Area.cs
public class Area
{
    [Key]
    public int id_area { get; set; }
    public required string nombre { get; set; }
    public required string descripcion { get; set; }
    public byte estado { get; set; }
    public DateTime fechaCreacion { get; set; }
    public int? usuarioCreacion { get; set; }
    public DateTime? fechaEdicion { get; set; }
    public int? usuarioEdicion { get; set; }
}
```

**Relaciones:**
- Un área tiene muchas categorías
- Un área tiene muchos usuarios
- Un área tiene muchas tareas

**Endpoints:**
- `GET /api/Area` - Listar áreas
- `GET /api/Area/{id}` - Obtener área
- `POST /api/Area` - Crear área
- `PUT /api/Area/{id}` - Actualizar área
- `DELETE /api/Area/{id}` - Eliminar área

**10.3. Gestión de Categorías**

Categorías dentro de cada área (ej: Hardware, Software en TI).

**Modelo:**

```7:23:backendTiketera/backendTiketera/Models/Admin/Categoria.cs
public class Categoria
{
    [Key]
    public int id_categoria { get; set; }
    public required string nombre { get; set; }
    public required string descripcion { get; set; }
    public byte estado { get; set; }
    public DateTime fechaCreacion { get; set; }
    public int? usuarioCreacion { get; set; }
    public DateTime? fechaEdicion { get; set; }
    public int? usuarioEdicion { get; set; }

    [ForeignKey("Area")]
    public int area_id { get; set; }
    public Area? Area { get; set; }
}
```

**Relaciones:**
- Una categoría pertenece a un área
- Una categoría tiene muchas subcategorías
- Una categoría tiene muchas tareas

**Endpoints:**
- `GET /api/Categoria` - Listar categorías
- `GET /api/Categoria/area/{areaId}` - Categorías por área
- `POST /api/Categoria` - Crear categoría
- `PUT /api/Categoria/{id}` - Actualizar categoría
- `DELETE /api/Categoria/{id}` - Eliminar categoría

**10.4. Gestión de Subcategorías**

Subcategorías dentro de cada categoría (ej: "Windows 10" dentro de "Software").

**Relaciones:**
- Una subcategoría pertenece a una categoría
- Una subcategoría tiene muchas tareas

**Endpoints:**
- `GET /api/Subcategoria` - Listar subcategorías
- `GET /api/Subcategoria/categoria/{categoriaId}` - Por categoría
- `POST /api/Subcategoria` - Crear
- `PUT /api/Subcategoria/{id}` - Actualizar
- `DELETE /api/Subcategoria/{id}` - Eliminar

**10.5. Gestión de Usuarios**

Sistema de autenticación y autorización.

**Modelo Usuario:**
- `IdUsuario`, `RolId`, `AreaId`
- Contraseña encriptada con BCrypt
- Relación 1:1 con InfoPersonal
- Relación con Rol

**Funcionalidades:**
- Login con JWT
- Registro de usuarios
- Cambio de contraseña
- Recuperación por email
- Gestión de perfiles

**Endpoints de Autenticación:**
- `POST /api/auth/login` - Iniciar sesión
- `POST /api/auth/register` - Registrar usuario
- `POST /api/auth/forgot-password` - Solicitar recuperación
- `POST /api/auth/validate-code` - Validar código
- `POST /api/auth/reset-password` - Restablecer contraseña

**10.6. Gestión de Roles y Permisos**

Sistema RBAC (Role-Based Access Control).

**Roles del Sistema:**
1. **Administrador (1)** - Control total del sistema
2. **Soporte Técnico (3)** - Gestión de tareas y asignaciones
3. **Usuario (2)** - Creación y seguimiento de tareas propias

**Permisos Granulares:**
- Crear tarea
- Editar tarea propia
- Asignar responsable
- Cambiar estado
- Ver estadísticas
- Gestionar usuarios
- Gestionar áreas/categorías
- Exportar reportes

**Relación Rol-Permiso:**
- Muchos a muchos
- Tabla intermedia: `RolPermisos`
- Permite asignar permisos específicos a cada rol

**Endpoints:**
- `GET /api/Rol` - Listar roles
- `POST /api/Rol` - Crear rol
- `GET /api/Permisos` - Listar permisos
- `POST /api/RolPermisos` - Asignar permiso a rol

**10.7. Gestión de Parámetros y Detalles**

Sistema de configuración dinámica del sistema.

**Modelo Parametro:**
- Define tipos de configuraciones
- Ejemplos: Estados, Prioridades, Tipos de documento

**Modelo DetaParametros:**
- Detalles concretos de cada parámetro
- Ejemplo: Estado "Pendiente" (ID 12), Prioridad "Alta" (ID 15)

**Uso en Tareas:**
- `estado_id` - FK a DetaParametros
- `prioridad_id` - FK a DetaParametros
- `sede_id` - FK a DetaParametros

**Endpoints:**
- `GET /api/Parametro` - Listar parámetros
- `GET /api/DetaParametros/parametro/{parametroId}` - Detalles por parámetro
- `POST /api/DetaParametros` - Crear detalle

**10.8. Gestión de Sede-Departamento**

Configuración de sedes y servicios del sistema.

**Clave Compuesta:**
- `IdSede` + `DetaparametroId`
- Relación con áreas geográficas

**10.9. Integración con Google Drive**

Subida y almacenamiento de archivos.

**Configuración:**
- Shared Drive ID configurado
- Folder ID para organización
- Autenticación OAuth 2.0

**Operaciones:**
- Subir archivo
- Eliminar archivo
- Obtener URL
- Verificar carpeta

**10.10. Sistema de Emails**

Notificaciones automáticas.

**Tipos de Email:**
- Nueva tarea creada
- Tarea asignada a responsable
- Cambio de estado
- Nuevo comentario
- Tarea finalizada y pendiente de calificación

**Configuración:**
- SMTP configurado en appsettings.json
- Plantillas personalizadas
- Asíncrono para no bloquear

**10.11. Gestión de Información Personal**

Información personal de usuarios (nombres, apellidos, contacto).

**Modelo InfoPersonal:**

```7:65:backendTiketera/backendTiketera/Models/Auth/InfoPersonal.cs
[Table("infoPersonal")]
public class InfoPersonal
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    [Column("id_infopersonal")]
    public int IdInfoPersonal { get; set; }

    [Required]
    [StringLength(100)]
    [Column("nombres")]
    public string Nombres { get; set; } = null!;

    [Required]
    [StringLength(100)]
    [Column("apellidos")]
    public string Apellidos { get; set; } = null!;

    [Column("tipoDocumento_id")]
    public int? TipoDocumento { get; set; } //FK a DetalleParametros - Opcional

    [Required]
    [StringLength(20)]
    [Column("numeroDocumento")]
    public string NumeroDocumento { get; set; } = null!;

    [Required]
    [StringLength(15)]
    [Column("celular")]
    public string Celular { get; set; } = null!;

    [Required]
    [StringLength(100)]
    [EmailAddress]
    [Column("email")]
    public string Email { get; set; } = null!;

    [Column("cargo_id")]
    public int? CargoId { get; set; } //FK a DetalleParametros - Opcional

    [ForeignKey("CargoId")]
    public virtual DetaParametros? Cargo { get; set; }

    [Column("tokenTemporal")]
    public Guid? TokenTemporal { get; set; }

    [Column("fechaCreacion")]
    public DateTime FechaCreacion { get; set; }

    [Column("usuarioCreacion")]
    public int? UsuarioCreacion { get; set; }

    [Column("fechaEdicion")]
    public DateTime? FechaEdicion { get; set; }

    [Column("usuarioEdicion")]
    public int? UsuarioEdicion { get; set; }
}
```

**Modelo Usuario:**

```8:68:backendTiketera/backendTiketera/Models/Auth/Usuario.cs
[Table("usuarios")]
public class Usuario
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    [Column("id_usuario")]
    public int IdUsuario { get; set; }

    [Column("jefeInmediato_id")]
    public int? JefeInmediatoId { get; set; }

    [ForeignKey("JefeInmediatoId")]
    public virtual Usuario? JefeInmediato { get; set; }

    [Column("area_id")]
    public int? AreaId { get; set; }

    [ForeignKey("AreaId")]
    public virtual Area? Area { get; set; }

    [Required]
    [Column("infoPersonal_id")]
    public int InfoPersonalId { get; set; }

    [ForeignKey("InfoPersonalId")]
    public virtual InfoPersonal? InfoPersonal { get; set; }

    [Required]
    [Column("estado", TypeName = "tinyint(1)")]
    public bool Estado { get; set; }

    [Required]
    [Column("rol_id")]
    public int RolId { get; set; }

    [ForeignKey("RolId")]
    public virtual Rol? Rol { get; set; }

    [Required]
    [StringLength(255)]
    [Column("contrasena")]
    public string Contrasena { get; set; } = null!;

    [Column("fechaCreacion")]
    public DateTime FechaCreacion { get; set; }

    [Column("usuarioCreacion")]
    public int? UsuarioCreacion { get; set; }

    [Column("fechaEdicion")]
    public DateTime? FechaEdicion { get; set; }

    [Column("usuarioEdicion")]
    public int? UsuarioEdicion { get; set; }

    [Column("codigo_verificacion")]
    public string? CodigoVerificacion { get; set; }

    [Column("codigo_expiracion")]
    public DateTime? CodigoExpiracion { get; set; }
}
```

**Funcionalidades:**
- Información personal vinculada 1:1 con Usuario
- Validación de email y teléfono
- Campos únicos: número de documento y celular
- Token temporal para recuperación de contraseña
- Relación con Cargo (DetaParametros)

**Endpoints:**
- `GET /api/InfoPersonal/{id}` - Obtener información personal
- `PUT /api/InfoPersonal/{id}` - Actualizar información
- `POST /api/InfoPersonal` - Crear información personal

---

**10.12. Gestión de Tareas (Ampliado)** ✅

Módulo principal que integra múltiples componentes del sistema.

**Modelo TareaComentario:**

```7:17:backendTiketera/backendTiketera/Models/Admin/TareaComentario.cs
public class TareaComentario
{
    [Key]
    public int id_tareaComentario { get; set; }
    public required string comentario { get; set; }
    public DateTime fechaCreacion { get; set; }
    public int usuarioCreacion { get; set; }
    public bool? leido { get; set; } = false; // Campo nullable para rastrear si el comentario ha sido leído

    public ICollection<Tarea_TareaComentario> Tarea_TareaComentarios { get; set; } = new List<Tarea_TareaComentario>();
}
```

**Modelo TareaCalificacion:**

```6:23:backendTiketera/backendTiketera/Models/Admin/TareaCalificacion.cs
public class TareaCalificacion
{
    [Key]
    public int id_tareaCalificacion { get; set; }
    
    public int tarea_id { get; set; }
    [ForeignKey("tarea_id")]
    public Tarea Tarea { get; set; } = null!;
    
    public int calificacion { get; set; } // 1-5
    public string? comentario { get; set; }
    
    public DateTime fechaCreacion { get; set; }
    public int usuarioCreacion { get; set; }
    
    public DateTime? fechaEdicion { get; set; }
    public int? usuarioEdicion { get; set; }
}
```

**Sistema de Comentarios:**
- Comentarios con fecha/hora completa
- Campo `leido` para seguimiento
- Notificaciones en tiempo real
- Historial completo de conversación
- Solo el creador puede marcar comentarios como leídos

**Sistema de Calificación:**
- Escala 1-5 estrellas
- Comentario opcional
- Relación 1:1 con Tarea
- Editable por el usuario

**Gestión de Documentos:**
- Subida a Google Drive
- Múltiples archivos por tarea
- Tipos permitidos: PDF, imágenes, Office
- Tamaño máximo: 100MB
- URLs persistentes en Drive

**Evidencias:**
- Campo `UrlEvidencia` en Tarea
- Subida por administradores/soporte
- Reemplazo automático de evidencia anterior
- Integración con Google Drive API

**Endpoints Adicionales:**
- `GET /api/tareas/comentarios-no-leidos/{userId}` - Tareas con comentarios nuevos
- `GET /api/tareas/estadisticas/{usuarioId}` - Estadísticas del usuario
- `POST /api/tareas/reporte-tareas-cerradas` - Generar Excel
- `GET /api/tareas/sin-responsable` - Tareas pendientes de asignación
- `PUT /api/tareas/calificacion/{calificacionId}/editar` - Editar calificación

---

**10.13. Estadísticas de Tareas**

Reportes y métricas del sistema de tareas.

**Métricas Incluidas:**
- Total de tareas creadas por usuario
- Tareas finalizadas
- Tareas pendientes de calificación
- Promedio de tiempo de resolución
- Distribución por área/categoría
- Calificación promedio

**DTO TareaEstadisticasDto:**
```csharp
public class TareaEstadisticasDto
{
    public int TotalTareas { get; set; }
    public int TareasEstadoFinalizado { get; set; }
    public List<TareaReadDto> TareasConEstadoFinalizado { get; set; }
}
```

**Reportes Disponibles:**
- Reporte de tareas cerradas (Excel)
- Filtrado por área, categoría, subcategoría
- Cálculo de horas de resolución
- Inclusión de calificación y comentarios
- Inclusión de usuarios (creador y responsable)

**Endpoints:**
- `GET /api/tareas/estadisticas/{usuarioId}` - Estadísticas del usuario
- `POST /api/tareas/reporte-tareas-cerradas` - Generar Excel
- `GET /api/EstadisticasTareas` - Estadísticas generales

**Características del Reporte Excel:**
- Encabezados con formato profesional
- Bordes y colores para mejor legibilidad
- Autoajuste de columnas
- Filtros en encabezados
- Información completa: fechas, usuarios, calificaciones, comentarios  

#### 11. Servicios de Integración

11.1. Google Drive Service  
- Configuración en `appsettings.json` (Shared Drive y Folder):
```18:21:backendTiketera/backendTiketera/appsettings.json
"GoogleDrive": {
  "SharedDriveId": "0ADFTfazVi0nnUk9PVA",
  "FolderId": "1KPOktfdHkEqPGMHdyu-8qqZD1tsDekgy"
}
```
- Autenticación: credenciales de servicio almacenadas de forma segura (no en repo)
- Operaciones soportadas:
  - Subir archivo (evidencias y documentos de tarea)
  - Eliminar archivo previo al reemplazo de evidencia
  - Verificación de carpeta e inventory de Shared Drives
- Consideraciones:
  - Tamaño máx. 100MB por archivo
  - Extensiones permitidas: .pdf, .jpg, .jpeg, .png, .doc, .docx, .xls, .xlsx, .txt, .zip, .rar
  - Manejo de errores con excepciones específicas y logging

11.2. Email Service  
- Proveedor SMTP configurable (ej. Gmail/empresa)
- Usos principales:
  - Notificación al crear tarea
  - Notificación al asignar responsable
  - Notificación al cambiar estado
  - Recordatorios/alertas
- Recomendaciones:
  - Usar contraseñas de aplicación
  - Trazas para auditoría
  - Plantillas de correo reutilizables

---

#### 12. Scripts SQL

Ubicación: `backendTiketera/backendTiketera/Scripts/`

12.1. Scripts de actualización de esquema  
- `agregar_campo_urlevidencia.sql`: agrega campo `urlevidencia` a `tarea` para evidencias
- `agregar_cargo_tarea.sql`: agrega `cargo_usuario_cliente` en `tarea`
- `agregar_sede_id_tarea.sql`: agrega `sede_id` a `tarea`
- `agregar_campo_leido_comentarios.sql`: agrega `leido` en `taracomentarios`
- `aplicar_campo_leido_nullable.sql` / `aplicar_campo_leido_nullable_final.sql`: hace `leido` nullable

12.2. Scripts de verificación/diagnóstico  
- `verificar_estructura_tablas.sql`, `verificar_estructura_tablas_estandar.sql`
- `verificar_campo_leido.sql`, `verificar_fecha_comentarios.sql`, `verificar_sede_id_tarea.sql`

12.3. Scripts de prueba  
- `probar_campo_leido.sql`, `probar_comentario_fecha_hora.sql`
- `probar_permisos_rol3.sql`, `probar_rutas_duplicadas.sql`

12.4. Documentación auxiliar  
- `documentacion_endpoint_evidencia.md` (flujo de evidencias)
- `documentacion_endpoint_tareas_cerradas.md` (reporte)
- `documentacion_rutas_tareas.md` (rutas principales)
- `cambios_permisos_rol3.md` (ajustes de permisos)

Buenas prácticas:
- Ejecutar primero scripts de actualización, luego verificación
- Respaldar la base antes de aplicar cambios
- Registrar fecha, versión y autor de cada ejecución

---

#### 13. Migraciones de Base de Datos

Ubicación: `backendTiketera/backendTiketera/Migrations/`

13.1. 20250618163204_FixTareaDocumentoForeignKey  
- Ajusta la clave foránea de `tarea` hacia `tareadocumento`
- Asegura integridad referencial para documentos principales

13.2. 20250701153958_AlmacenarHoraEnFechasTarea  
- Establece tipo `datetime(6)` para `fechaCreacion` de `taracomentarios`  
- Objetivo: preservar fecha y hora con precisión de microsegundos

13.3. 20250710215322_CambiarRelacionTareaCalificacionA1a1  
- Cambia a relación 1:1 entre `tarea` y `tarea_calificacion`  
- FK única en `tarea_calificacion.tarea_id` y borrado en cascada

13.4. Comandos útiles  
```bash
# Crear nueva migración
dotnet ef migrations add NombreMigracion

# Aplicar migraciones
dotnet ef database update

# Revertir a un snapshot previo
dotnet ef database update 20250618163204_FixTareaDocumentoForeignKey
```

---

#### 14. Seguridad
14.1. Configuración JWT  
- Emisor, audiencia, clave y duración en `appsettings.json`:
```12:17:backendTiketera/backendTiketera/appsettings.json
"JwtSettings": {
  "Key": "ESTA_ES_UNA_CLAVE_SECRETA_MUY_LARGA_Y_ALEATORIA_PARA_PROBAR_DEBE_SER_MAS_COMPLEJA",
  "Issuer": "tu-aplicacion-issuer",
  "Audience": "tu-aplicacion-audience",
  "DurationInMinutes": "60"
}
```
- Validaciones habilitadas en `Program.cs`:
```54:72:backendTiketera/backendTiketera/Program.cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["JwtSettings:Issuer"],
        ValidAudience = builder.Configuration["JwtSettings:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(builder.Configuration["JwtSettings:Key"]!))
    };
});
```

14.2. CORS  
- Política abierta para desarrollo (ajustar en producción):
```36:46:backendTiketera/backendTiketera/Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll",
        policy =>
        {
            policy.AllowAnyOrigin()
                  .AllowAnyHeader()
                  .AllowAnyMethod();
        });
});
...
app.UseCors("AllowAll");
```

14.3. Validación de Datos  
- Atributos de validación en modelos (`[Required]`, `[StringLength]`, `[EmailAddress]`)
- Validaciones de negocio en Services (permisos, transiciones de estado, calificación 1-5)
- Sanitización de inputs del frontend (HTML5 y validación adicional)

14.4. Manejo de Secrets  
- No commitear credenciales ni claves en repo
- Usar Secret Manager/variables de entorno para claves JWT, SMTP y credenciales de Google
- Rotación de claves y contraseñas de aplicación

Buenas prácticas:
- Forzar HTTPS (`app.UseHttpsRedirection()`)
- Establecer expiración de token y refresco controlado en frontend
- Limitar CORS a orígenes permitidos en producción

---

#### 15. Logging y Monitoreo

15.1. Configuración de Logging  
- Niveles configurados en `appsettings.json`:
```2:6:backendTiketera/backendTiketera/appsettings.json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning"
  }
}
```
- Recomendación: usar categorías y niveles adecuados (Information para flujo, Warning para anomalías, Error para fallos)

15.2. Correlación y Traza  
- Incluir identificadores de solicitud en logs para trazar fallos
- Estructurar mensajes de logs en Services críticos (creación de tareas, subida de evidencias)

15.3. Monitoreo de Rendimiento  
- Health checks (sugerido) para DB y Google Drive
- Métricas básicas: tiempos de respuesta, tasa de errores, colas de email
- Integración sugerida: Application Insights, Prometheus/Grafana

Buenas prácticas:
- No loggear datos sensibles (contraseñas, tokens)
- Agregar contexto (IDs de usuario/tarea) en logs de operaciones
- Trazas en operaciones con transacciones y con servicios externos

---

#### 16. Testing

16.1. Testing Unitario (Backend)  
- Alcance: Services y validaciones de negocio
- Recomendado: xUnit/NUnit + Moq/FakeItEasy
- Casos:
  - Reglas de permisos (roles 1/3)
  - Transiciones de estado válidas/invalidas
  - Calificación (1-5) y edición
  - Validación de archivos (tamaño/extensión)

16.2. Testing de Integración (Backend)  
- `WebApplicationFactory` para levantar API en memoria
- DB de prueba (MySQL de test o InMemory si aplica)
- Casos:
  - Autenticación JWT y protección de endpoints
  - Flujo de creación de tarea + comentario + calificación
  - Reporte de tareas cerradas (respuesta binaria Excel)

16.3. Testing de Endpoints  
- Verificar códigos HTTP (200/201/400/401/403/404)
- Contratos de entrada/salida (DTOs)
- Idempotencia en operaciones PUT/POST cuando aplique

Sugerencias:
- Semillas de datos controladas para usuarios/roles/áreas
- Ejecutar pruebas en CI con base aislada

---

#### 17. Build y Despliegue

17.1. Compilación del Proyecto  
```bash
# Debug
dotnet build

# Release
dotnet build --configuration Release
```

17.2. Publicación  
```bash
# Publicar self-contained (opcional añadir -r win-x64/linux-x64)
dotnet publish -c Release -o publish
```
Contenido esperado en `backendTiketera/backendTiketera/publish/` (binarios y `appsettings` para el entorno de despliegue).

17.3. Configuración por Ambiente  
- `appsettings.Development.json`: desarrollo local
- `appsettings.json`: valores por defecto
- `ASPNETCORE_ENVIRONMENT`: `Development`, `Staging`, `Production`
- Variables de entorno para `ConnectionStrings`, `JwtSettings:Key`, SMTP y Google Drive

17.4. Despliegue (IIS/Linux/Contenedor)  
- IIS: crear sitio, apuntar a carpeta `publish/`, habilitar `web.config` si aplica
- Linux (systemd): servicio que ejecute `dotnet backendTiketera.dll`
- Docker (sugerido): imagen multi-stage con `dotnet publish` y ejecución en runtime  

Buenas prácticas:
- Separar configuraciones sensibles en variables de entorno/secret manager
- Migrar la base antes de levantar la app: `dotnet ef database update`
- Probar health endpoints tras el despliegue

---

#### 18. Troubleshooting
18.1. Problemas Comunes  
- Error de conexión a BD (MySQL): revisar `ConnectionStrings:DefaultConnection` y credenciales; verificar que MySQL está levantado y accesible
- 401/403 en endpoints: verificar JWT, vencimiento de token, `Issuer`/`Audience` y rol requerido
- CORS en frontend: si el navegador bloquea, ajustar política CORS para incluir el origen del frontend
- Subida de archivos falla: tamaño >100MB o extensión no permitida; revisar Google Drive credenciales/ids
- Reporte Excel vacío: fechas invertidas o no hay datos cerrados en rango; revisar filtros

18.2. Soluciones  
- Habilitar logs a nivel `Information/Debug` temporalmente para rastrear
- Probar endpoints con `curl`/Postman incluyendo `Authorization: Bearer {token}`
- Validar migraciones: `dotnet ef database update` y revisar `Migrations/`
- Re-generar token con login y reintentar

18.3. Logs y Debugging  
- Revisar consola/servidor por trazas en `TareaService` (creación, comentarios, calificación, evidencias)
- Añadir IDs de correlación en logs de peticiones
- Usar `try/catch` solo con manejo significativo; evitar silenciar errores

---

### INTEGRACIÓN FRONTEND-BACKEND

#### 1. Flujo de Autenticación

Resumen del flujo:
1) El usuario envía credenciales desde el frontend al endpoint de login.
2) El backend valida y emite un JWT con claims (`rolId`, `areaId`, `nameid`, `unique_name`).
3) El frontend almacena el token en `localStorage` y protege rutas con HOCs.

Endpoint de login (frontend):
```1:44:frontendTiketera/frontend-tiketera/src/services/Auth/loginService.js
const API_BASE_URL = process.env.REACT_APP_API_URL;
const LOGIN_ENDPOINT = `${API_BASE_URL}auth/login`; // Endpoint para login

export const loginUser = async (credentials) => {
  try {
    console.log('API_BASE_URL:', API_BASE_URL, 'LOGIN_ENDPOINT:', LOGIN_ENDPOINT);
    const response = await fetch(LOGIN_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(credentials),
    });
    const contentType = response.headers.get('content-type') || '';
    let responseData = null;
    if (contentType.includes('application/json')) {
      responseData = await response.json().catch(() => null);
    } else {
      const text = await response.text().catch(() => '');
      responseData = text ? { message: text } : null;
    }

    if (!response.ok) {
      console.error('Error en la petición de login:', response.status, responseData);
      return { success: false, message: (responseData && (responseData.message || responseData.error)) || 'Error al iniciar sesión. Verifique sus credenciales.' };
    }
    
    // Asumiendo que el token principal viene en responseData.token
    if (responseData && responseData.token) {
      localStorage.setItem('authToken', responseData.token); // Almacenar el token principal
      return { success: true, data: responseData };
    } else {
      console.error('Token no encontrado en la respuesta de login exitoso');
      return { success: false, message: 'Respuesta inesperada del servidor.' }; 
    }

  } catch (error) {
    console.error('Error de conexión o al procesar la solicitud de login:', error);
    return { success: false, message: 'Error de conexión o al procesar la solicitud.' };
  }
};
```

Protección de rutas (frontend):
```1:25:frontendTiketera/frontend-tiketera/src/routes/withAuth.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { jwtDecode } from 'jwt-decode';

const withAuth = (WrappedComponent) => {
  const AuthComponent = (props) => {
    const token = localStorage.getItem('authToken');

    if (!token) {
      return <Navigate to="/auth/login" replace />;
    }

    try {
      jwtDecode(token); // Solo para validar el token
      return <WrappedComponent {...props} />;
    } catch (error) {
      console.error("Error decodificando el token:", error);
      return <Navigate to="/auth/login" replace />;
    }
  };

  return AuthComponent;
};

export default withAuth;
```

Autorización por rol (admin/soporte):
```1:36:frontendTiketera/frontend-tiketera/src/routes/withAuthAdmin.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { jwtDecode } from 'jwt-decode';

const withAuthAdmin = (WrappedComponent) => {
  const AuthComponent = (props) => {
    const token = localStorage.getItem('authToken');

    if (!token) {
      return <Navigate to="/auth/login" replace />;
    }

    try {
      const decodedToken = jwtDecode(token);
      const userRoleId = decodedToken.rolId; 

      if (userRoleId === "1" || userRoleId === "3") {
        return <WrappedComponent {...props} />;
      } else {
        return <Navigate to="/home" replace />;
      }
    } catch (error) {
      console.error("Error decodificando el token:", error);
      return <Navigate to="/auth/login" replace />;
    }
  };

  return AuthComponent;
};

export default withAuthAdmin;
```

Notas:
- El backend valida el JWT y los claims en cada request protegida.
- El frontend redirige a `/auth/login` si no hay token o es inválido.

---

#### 2. Comunicación API

Base URL (frontend):
- Variable `REACT_APP_API_URL` define la URL del backend, p. ej. `http://localhost:5164/api/`

Headers y autenticación:
- JSON por defecto: `Content-Type: application/json`
- Autenticación: `Authorization: Bearer {token}`

Manejo de respuestas (ejemplo real de login):
- Soporta `application/json` y texto plano de fallback
- Protocolo de retorno estándar en servicios: `{ success, data, message }`

Códigos de estado usados en el backend:
- 200 OK/201 Created: éxito
- 400 Bad Request: validaciones fallidas/negocio
- 401 Unauthorized: token ausente/ inválido
- 403 Forbidden: sin permisos (rol/política)
- 404 Not Found: recurso inexistente
- 413/415: errores de subida de archivos (tamaño/tipo)
- 500: error interno

CORS (backend): política abierta en dev y configurable para prod:
```36:46:backendTiketera/backendTiketera/Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll",
        policy =>
        {
            policy.AllowAnyOrigin()
                  .AllowAnyHeader()
                  .AllowAnyMethod();
        });
});
...
app.UseCors("AllowAll");
```

Buenas prácticas:
- Manejar errores en frontend con mensajes del backend (`message`/`error`)
- Retentar/feedback al usuario en errores transitorios
- Usar DTOs para requests/responses consistentes

---

#### 3. Variables de Entorno

3.1. Frontend (`.env`)
```env
REACT_APP_API_URL=http://localhost:5164/api/
```
- Debe comenzar con `REACT_APP_` para estar disponible en React.

3.2. Backend (`appsettings.json` y variables de entorno)
```9:21:backendTiketera/backendTiketera/appsettings.json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Port=3306;Database=appticketera;User=root;Password="
},
"JwtSettings": {
  "Key": "ESTA_ES_UNA_CLAVE_SECRETA_MUY_LARGA_Y_ALEATORIA_PARA_PROBAR_DEBE_SER_MAS_COMPLEJA",
  "Issuer": "tu-aplicacion-issuer",
  "Audience": "tu-aplicacion-audience",
  "DurationInMinutes": "60"
},
"GoogleDrive": {
  "SharedDriveId": "0ADFTfazVi0nnUk9PVA",
  "FolderId": "1KPOktfdHkEqPGMHdyu-8qqZD1tsDekgy"
}
```

3.3. Configuración por ambiente
- `ASPNETCORE_ENVIRONMENT` = `Development` | `Staging` | `Production`
- Variables de entorno para sobreescribir: `ConnectionStrings__DefaultConnection`, `JwtSettings__Key`, SMTP, Google Drive
- En frontend, múltiples `.env` por ambiente (`.env.development`, `.env.production`)

---

### ANEXOS

#### A. Glosario de Términos  
#### B. Diagramas  
- Diagrama de Arquitectura  
- Diagrama de Base de Datos  
- Diagrama de Flujo de Datos  
#### C. Referencias y Recursos  
#### D. Checklist de Despliegue  

---

## Notas de Desarrollo

**Versión del Manual:** 1.0  
**Última Actualización:** Enero 2025  
**Framework Frontend:** React 19.1.0  
**Framework Backend:** .NET 9.0  
**Base de Datos:** MySQL (Pomelo.EntityFrameworkCore.MySql 8.0.3)  
**Autenticación:** JWT (JwtBearer 9.0.5)  
**Integraciones:** Google Drive API

