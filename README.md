# La Divine — Backend

API REST para un sistema web de gestión de funciones teatrales, reservas y venta de entradas, desarrollado en equipo en la asignatura Ingeniería de Software de la Universidad Católica del Norte durante el primer semestre de 2026. El proyecto se realizó en un contexto de simulación profesional con un cliente.

## Funcionalidades

- Autenticación mediante JWT, registro y administración de usuarios y roles.
- Registro de funciones teatrales y consulta de cartelera con filtros de nombre y fecha.
- Gestión de reservas y disponibilidad de asientos.
- Integración con un servicio de pagos y generación de reportes de ventas.
- Servicios de generación de documentos PDF, imágenes y correo electrónico.

## Tecnologías y arquitectura

| Tecnología | Propósito |
| --- | --- |
| C#, ASP.NET Core y .NET 10 | API REST y lógica de negocio |
| Entity Framework Core y Npgsql | Persistencia en PostgreSQL (Neon en el proyecto original) |
| JWT Bearer y BCrypt | Autenticación y gestión de contraseñas |
| Swagger / OpenAPI | Documentación de la API |
| QuestPDF | Generación de documentos PDF |
| Cloudinary y SendGrid | Servicios de imágenes y correo electrónico |
| Dockerfile | Definición de contenedor incluida en el repositorio |

La aplicación se organiza en controladores, servicios, interfaces, modelos y objetos de transferencia de datos (DTO). Los controladores reciben las solicitudes HTTP; los servicios encapsulan la lógica de negocio; Entity Framework Core gestiona la persistencia.

```text
.
├── Program.cs
├── backend.csproj
├── appsettings.example.json
├── Dockerfile
├── Properties/
└── src/
    ├── Controller/           # Auth, User, Function, Reservation, Payment, Report
    ├── Db/                   # Contexto, migraciones y Seeder
    ├── Dtos/                 # Objetos de transferencia de datos
    ├── Model/                # Entidades del dominio
    ├── Services/             # Lógica de negocio y servicios externos
    │   └── Interfaces/       # Contratos de servicios
    ├── Templates/            # Plantillas de correo
    └── Utils/                # Generación de JWT y utilidades
```

## Contribuciones personales

Mi rol durante el proyecto académico fue líder de equipo y desarrollador de software. Las contribuciones técnicas identificadas en el historial incluyen:

- Implementación del reporte de ventas y corrección de validaciones de sus datos.
- Implementación de la consulta de cartelera y corrección de la visualización de funciones vigentes.
- Integración de ramas y pull requests del equipo.

El frontend se desarrolló en un repositorio separado. El conjunto de funcionalidades descrito corresponde al trabajo colectivo, no exclusivamente a mis aportes.

## Configuración local

### Prerrequisitos

- SDK de .NET 10.
- Una instancia de PostgreSQL destinada a desarrollo.
- Configuración de los servicios externos requeridos por las funcionalidades que se utilicen.

El archivo `appsettings.example.json` es una plantilla, no contiene credenciales operativas y no se carga automáticamente. Copiarlo como `appsettings.json` para una configuración local o utilizar variables de entorno. Los archivos con secretos deben mantenerse fuera del control de versiones.

| Parámetro | Uso |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | Cadena de conexión PostgreSQL |
| `Jwt__Key`, `Jwt__Issuer`, `Jwt__Audience`, `Jwt__ExpireMinutes` | Configuración y duración de JWT |
| `PaymentApi__BaseUrl` | URL del servicio de pagos de desarrollo |
| `Cloudinary__CloudName`, `Cloudinary__ApiKey`, `Cloudinary__ApiSecret` | Configuración del servicio de imágenes |
| `SendGrid__ApiKey`, `SendGrid__FromEmail`, `SendGrid__FromName` | Configuración del servicio de correo |
| `ADMIN_PASSWORD` | Contraseña de inicialización del administrador, según el entorno |
| `ASPNETCORE_ENVIRONMENT` | Entorno de ejecución |

Los parámetros de Cloudinary y SendGrid están referenciados en los servicios de la versión actual. La plantilla incluye estos campos sin credenciales operativas. No utilizar cuentas, bases de datos ni servicios del proyecto original.

### Restauración y compilación

Desde la raíz de este repositorio:

```bash
dotnet restore
dotnet build
```

Para una ejecución local, configurar primero una base de datos de desarrollo, revisar las migraciones, el Seeder, los servicios de pagos y correo y los demás parámetros de inicio. El comando de ejecución del proyecto es `dotnet run`; no debe utilizarse con credenciales o infraestructura ajenas. Consultar `Properties/launchSettings.json` para los perfiles de ejecución. La documentación original describe Swagger en el entorno Development y CORS para el frontend local en `http://localhost:5173`.

El frontend actual espera la URL base `http://localhost:5000/api`; ajustar la configuración local de ambos componentes si se utiliza otro puerto.

## Referencia de endpoints

Los siguientes endpoints fueron documentados por el equipo durante las dos primeras iteraciones. No constituyen un inventario exhaustivo de la versión final. Los controladores de pagos y reportes también están presentes en el código, pero sus rutas no se reproducen aquí sin verificarlas.

| Método | Ruta | Acceso documentado | Descripción |
| --- | --- | --- | --- |
| POST | `/api/auth/login` | Público | Inicio de sesión y emisión de JWT |
| POST | `/api/auth/register` | Público | Registro de cliente |
| PATCH | `/api/auth/change-password` | User, Admin | Cambio de contraseña |
| GET | `/api/user` | Admin | Listado de usuarios |
| GET | `/api/user/search?email=...` | Admin | Búsqueda por correo |
| PATCH | `/api/user/{id}/status` | Admin | Habilitación o deshabilitación |
| POST | `/api/function` | Admin | Registro de función (FUN-001) |
| GET | `/api/function` | Admin | Listado de funciones |
| GET | `/api/function/cartelera?name=&date=` | User, Admin | Consulta de funciones vigentes (FUN-002) |
| GET | `/api/reservation/seats/{functionId}` | User, Admin | Disponibilidad de asientos (FUN-003) |
| POST | `/api/reservation` | User | Creación de reserva (FUN-003) |
| GET | `/api/reservation/my-reservations` | User | Historial de reservas (FUN-004) |
| DELETE | `/api/reservation/{code}` | User | Anulación de reserva (TAR-002) |

Según la documentación original, los endpoints de reserva identifican al usuario a partir del token JWT.

## Casos de prueba documentados

| Caso | Resultado esperado documentado |
| --- | --- |
| Credenciales incorrectas | HTTP 401 con mensaje de error |
| Token ausente o inválido | HTTP 401 Unauthorized |
| Búsqueda de correo no registrado | Mensaje de usuario no registrado |
| Fecha de función pasada | Rechazo de la fecha |
| Conflicto de día de función | Mensaje de función existente |
| Asiento no disponible | Rechazo de selección |
| Usuario sin reservas | Mensaje de ausencia de reservas |
| Anulación de reserva no pagada | Rechazo de la anulación |

Son casos de prueba de la documentación original; no se presentan como resultados de pruebas ejecutadas sobre esta copia.

## Convenciones de desarrollo

Código fuente preferentemente en inglés y documentación en español. Clases, interfaces y DTO en PascalCase; variables y parámetros en camelCase; interfaces con prefijo `I`.

## Sobre esta copia

Proyecto académico colaborativo adaptado para portafolio. Se conserva la atribución del equipo en el historial Git. El historial de esta copia fue reescrito para retirar archivos de configuración sensibles; por ello algunos identificadores y la cantidad de commits únicos difieren del original. Se verificó la correspondencia del contenido versionado de las 109 versiones originales, exceptuando los archivos de configuración retirados.

La configuración de ejemplo es posterior al proyecto académico. La compilación, las pruebas y el despliegue de esta copia no han sido verificados nuevamente.
