ShipNow API
API profesional para la gestión logística de envíos desarrollada en Node.js + Express + MongoDB, implementando una arquitectura por capas estricta (Controller -> Service -> Repository / DAO), logging centralizado con Winston, suite de testing funcional con Mocha/Chai/Supertest, documentación interactiva con Swagger, manejo de archivos con Multer y containerización con Docker.

🛠️ Tecnologías y Herramientas
Entorno: Node.js, Express.js
Base de Datos y ODM: MongoDB, Mongoose
Documentación: OpenAPI 3.0, Swagger UI
Testing: Mocha, Chai, Supertest
Logging y Monitoreo: Winston, winston-daily-rotate-file
Carga de Archivos: Multer
Mocks y Datos de Prueba: Faker
Containerización: Docker, Dockerfile multi-stage
🏗️ Arquitectura del Proyecto
El proyecto implementa el principio de responsabilidad única (SRP) y bajo acoplamiento con la siguiente estructura:

Repository / DAO (Capa de Acceso a Datos): Encapsula las operaciones sobre la base de datos (find, create, update, delete). Si cambia la tecnología de persistencia, solo se modifica esta capa.
Service (Capa de Lógica de Negocio): Contiene las reglas del dominio (validación de estados, stock, duplicados). No conoce detalles de Express (req, res) ni de Mongoose; lanza excepciones con CustomError.
Controller (Capa de Presentación): Valida y parsea parámetros de entrada (params, query, body), delega en el servicio y estructura la respuesta HTTP.
⚙️ Instalación y Configuración Local
1. Clonar el repositorio e instalar dependencias
git clone https://github.com/NahuelCoronel/Backend-III.git
cd Backend-III
npm install

2. Variables de entorno
Crear un archivo .env en la raíz tomando como base el archivo .env.example:
PORT=8080
MONGODB_URI=mongodb://localhost:27017/shipnow
NODE_ENV=development

3. Ejecución
Modo desarrollo (con nodemon): npm run dev
Modo producción: npm start
El servidor quedará disponible en http://localhost:8080.

🐳 Despliegue con Docker
El proyecto cuenta con un Dockerfile optimizado y un .dockerignore para excluir dependencias y archivos sensibles.

Construir la imagen:
docker build -t shipnow-api .

Ejecutar el contenedor:
docker run -d -p 8080:8080 --name shipnow-container --env-file .env shipnow-api

Puerto expuesto: 8080

Health Check en contenedor: http://localhost:8080/api/health

🧪 Testing Automatizado
La suite de pruebas funcionales evalúa la integración de los endpoints principales, validaciones de esquema y respuestas HTTP:

npm test

Cobertura de tests:
Swagger (/api/docs): Renderizado de la UI (200) y rutas inválidas (404).
Logger (/api/loggerTest): Emisión y diagnóstico de los 6 niveles de log.
Mocks (/api/mocks): Generación en memoria (200), error con qty inválido (400) y seeding (201).
Órdenes (/api/orders): Listado (200), creación exitosa (201), validación de schema (400) y orden inexistente (404).
Usuarios (/api/users): Listado (200), registro (201), campos faltantes (400) y usuario inexistente (404).
📖 Documentación Interactiva (Swagger)
Acceso con el servidor en ejecución:

URL: http://localhost:8080/api/docs
Módulos documentados:
Users (/api/users): Operaciones CRUD sobre usuarios y carga de documentación.
Orders (/api/orders): Creación, paginación dinámica y comprobantes de entrega.
Deliveries (/api/deliveries): Registro y seguimiento logístico con paginación.
Mocks (/api/mocks): Generación de datos simulados y seeding masivo.
Logger (/api/loggerTest): Endpoint de diagnóstico técnico para validar transportes de Winston.
🪵 Logging y Monitoreo con Winston
Sistema estructurado de logs mediante Winston y rotación diaria con winston-daily-rotate-file:

Niveles configurados: fatal (0), error (1), warning (2), info (3), http (4), debug (5).
Entorno de desarrollo (NODE_ENV=development): Muestra todos los niveles por consola con colores y formato legible.
Entorno de producción (NODE_ENV=production): Muestra en consola a partir del nivel info y persiste error y fatal en archivos rotativos en /logs/ (errors-YYYY-MM-DD.log, 20 MB máx., retención de 14 días).
Endpoint de diagnóstico: GET /api/loggerTest
📁 Carga de Archivos y Comprobantes (Multer)
Configuración desacoplada en middleware con validación de extensiones y límites de tamaño (5 MB por archivo):

Documentos de usuario:
POST /api/users/:uid/documents (multipart/form-data, campo documents)
Directorio: uploads/documents/
Comprobante de entrega en órdenes:
POST /api/orders/:oid/receipt (multipart/form-data, campo receipt)
Directorio: uploads/receipts/
En MongoDB solo se persisten metadatos (originalName, filename, path, mimetype, size, documentType, uploadedAt), manteniendo la base de datos liviana.

🛡️ Manejo Centralizado de Errores y Seguridad
Paginación dinámica: Los listados (/api/orders, /api/deliveries, /api/users, /api/products) reciben parámetros limit, page, sort y status para evitar sobrecarga de memoria.
CustomError & EErrors: Diccionario de códigos estandarizados (NOT_FOUND_ERROR, BAD_REQUEST_ERROR, INVALID_TYPES_ERROR, ROUTING_ERROR).
Middleware Global de Errores: Intercepta excepciones y garantiza respuestas estructuradas y consistentes.
Políticas de Exclusión (.gitignore y .dockerignore):
node_modules/
.env
uploads/ (archivos subidos en runtime)
logs/ (archivos rotativos generados)
coverage/
