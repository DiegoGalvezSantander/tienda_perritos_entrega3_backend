🐾 TiendaDeMascotas - Backend (Microservicios)
Este repositorio contiene el código fuente del backend para la plataforma TiendaDeMascotas (Proyecto LevelUp), desarrollado como parte del Examen Final Transversal (EFT) para la asignatura de Desarrollo Fullstack II (DSY1104).

El sistema está construido bajo una arquitectura de microservicios utilizando Spring Boot, comunicados entre sí mediante APIs REST y protegidos con autenticación JWT.

🏗️ Arquitectura y Módulos
El proyecto está dividido en tres microservicios independientes, cada uno con su propia base de datos MySQL:

ms-usuarios (Puerto 8081): Gestión de identidad, autenticación (Login/Registro), emisión de tokens JWT, manejo de roles (ADMIN, VENDEDOR, CLIENTE) y CRUD de usuarios.

ms-productos (Puerto 8082): Gestión del catálogo de productos, categorías, control de stock, y descuento automático de inventario (se comunica internamente con ms-ventas).

ms-ventas (Puerto 8083): Procesamiento de compras (Checkout), generación de boletas, cálculo de totales y generación de reportes de ventas. Se comunica con ms-productos para validar y descontar stock.

🛠️ Tecnologías Utilizadas
Lenguaje: Java 21

Framework: Spring Boot 4.1.2

Seguridad: Spring Security + JWT (JSON Web Tokens)

Persistencia: Spring Data JPA / Hibernate

Base de Datos: MySQL 8 (contenedores Docker)

Documentación API: Swagger / OpenAPI 3.0

Testing: JUnit 5 + Mockito

Herramientas: Maven, Docker.

🚀 Requisitos Previos
Para ejecutar este proyecto localmente, necesitas tener instalado:

Java JDK 21

Docker Desktop (para levantar las bases de datos)

Un IDE de preferencia (Recomendado: Visual Studio Code con Extension Pack for Java, o IntelliJ IDEA).

⚙️ Instrucciones de Ejecución Paso a Paso
Sigue estos pasos exactos para levantar el entorno completo sin errores:

Paso 1: Levantar las Bases de Datos (Docker)
Abre una terminal en la carpeta raíz del backend (donde se encuentra el archivo docker-compose.yml) y ejecuta:

docker compose up -d

(Esto iniciará los 3 contenedores de MySQL en sus respectivos puertos).

Paso 2: Levantar los Microservicios (Spring Boot)
⚠️ ¡IMPORTANTE!
Los microservicios DEBEN ser iniciados UNO A UNO, no todos a la vez.
Debes esperar a que el primero termine de cargar (verás el mensaje Started ...Application en la consola) antes de iniciar el siguiente. Esto evita conflictos de memoria y asegura que las conexiones a la base de datos se establezcan correctamente.

Debes ejecutar los archivos principales (Application.java) en el siguiente orden:

Ejecutar MsUsuariosApplication.java (Esperar a que levante en el puerto 8081).

Ejecutar MsProductosApplication.java (Esperar a que levante en el puerto 8082).

Ejecutar MsVentasApplication.java (Esperar a que levante en el puerto 8083).

Paso 3: Levantar el Frontend
Una vez que los 3 microservicios estén corriendo, dirígete a la carpeta del Frontend (React), instala las dependencias y ejecuta la aplicación:

npm install
npm start

🧪 Pruebas Unitarias y Cobertura
El proyecto cuenta con una suite de pruebas unitarias para validar la lógica de negocio y el manejo de excepciones en los servicios.

Para ejecutar las pruebas y generar el reporte de cobertura (JaCoCo), puedes usar el panel de Maven de tu IDE (Lifecycle -> verify) o ejecutar en la terminal de cada microservicio:

mvn clean test jacoco:report

El reporte de cobertura se generará en: target/site/jacoco/index.html.

📚 Documentación de la API (Swagger)
Una vez que los microservicios estén en ejecución, puedes explorar y probar todos los endpoints de la API de forma interactiva a través de Swagger UI:

ms-usuarios: http://localhost:8081/swagger-ui/index.html

ms-productos: http://localhost:8082/swagger-ui/index.html

ms-ventas: http://localhost:8083/swagger-ui/index.html

👥 Autores
Diego Gálvez

Jose Vallejos

Tomas Huriqueo

Proyecto desarrollado para la carrera de Desarrollo de Software en DuocUC.

