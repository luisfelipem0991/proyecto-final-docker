Este proyecto consiste en una aplicación web diseñada bajo una arquitectura de microservicios, utilizando herramientas como Docker y Docker Compose para su despliegue y gestión. La solución está dividida en tres servicios principales: el frontend, el backend y la base de datos, cada uno ejecutándose en contenedores independientes pero interconectados dentro de una misma red Docker.

Arquitectura del sistema

La estructura general sigue un modelo de tres capas:

Frontend (Angular + Nginx)
Backend API (NestJS)
Base de Datos (PostgreSQL)

Estos componentes se comunican entre sí mediante una red interna llamada teslo-network, definida en el archivo docker-compose.yml.

Organización del proyecto

El proyecto está estructurado de la siguiente manera:

Archivo principal docker-compose.yml
Scripts de ejecución (start.sh y stop.sh)
Carpeta del frontend (Angular), que incluye su propio Dockerfile
Carpeta del backend (NestJS), también con su Dockerfile

Docker Compose se encarga de automatizar todo el proceso, incluyendo la construcción de imágenes, la creación de contenedores, la configuración de la red y la gestión de volúmenes para persistencia de datos.

Descripción de los servicios

Frontend
Está desarrollado con Angular y se construye mediante un Dockerfile que utiliza múltiples etapas. Primero se compila la aplicación, luego se copian los archivos generados y finalmente se sirven usando Nginx. Este servicio se comunica con el backend a través de solicitudes HTTP.
Se accede desde: http://localhost

Backend
Implementado con NestJS, se encarga de manejar la lógica del sistema, incluyendo rutas de la API, autenticación y conexión con la base de datos. Utiliza variables de entorno definidas en un archivo .env para establecer la conexión con PostgreSQL.
Se accede desde: http://localhost:3000/api

Base de datos
Se utiliza PostgreSQL (versión 14.3) en un contenedor independiente. Los datos se almacenan en un volumen persistente llamado postgres-data, lo que garantiza que la información no se pierda aunque el contenedor se detenga o elimine.
Se accede mediante: localhost:5432

Ejecución del proyecto
Clonar el repositorio
Ingresar a la carpeta del proyecto
Crear el archivo .env (ya sea copiando uno existente o generándolo manualmente)
Ejecutar el comando docker compose up --build para construir y levantar los servicios
Acceder a la aplicación desde el navegador y los endpoints correspondientes

En resumen, este proyecto demuestra cómo implementar una aplicación moderna desacoplada, donde cada componente funciona de manera independiente pero coordinada, facilitando la escalabilidad, el mantenimiento y el despliegue.