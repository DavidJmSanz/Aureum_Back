# Aureum · Backend

API REST para la gestión de una barbería: barberos, servicios, disponibilidad y reserva de citas. Proyecto académico colaborativo, publicado como parte del portafolio de DavidJmSanz.

## Tecnologías

Java 25, Quarkus 3.34, Jakarta REST, Hibernate ORM con Panache, PostgreSQL, Bean Validation y Maven. Incluye un Dockerfile para empaquetar la aplicación.

## Funcionalidades

- Registro y consulta de barberos y servicios.
- Consulta de días laborales y horarios disponibles.
- Solicitud de citas y validación de disponibilidad.
- Respuestas de error para las validaciones del dominio.

## Ejecutar en Windows

Requisitos: JDK 25 y una base de datos PostgreSQL propia. Desde PowerShell, configura las variables en la misma sesión donde iniciarás la aplicación:

```powershell
$env:DB_URL = 'jdbc:postgresql://localhost:5432/aureum'
$env:DB_USERNAME = 'tu_usuario'
$env:DB_PASSWORD = 'tu_contrasena'
$env:CORS_ORIGINS = 'http://localhost:4200'
.\mvnw.cmd quarkus:dev
```

El puerto predeterminado es `8899`; puede cambiarse mediante `PORT`. La configuración HTTP utiliza el prefijo `api`; algunos recursos también declaran su propio prefijo `/api`.

En Linux/macOS configura las mismas variables con `export` y ejecuta `./mvnw quarkus:dev`.

## Empaquetar

```powershell
.\mvnw.cmd package
java -jar target/quarkus-app/quarkus-run.jar
```

Con Docker: `docker build -t aureum-back .`. Al ejecutar el contenedor, proporciona `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` y `CORS_ORIGINS`.

## Repositorio relacionado

[Frontend Angular](https://github.com/DavidJmSanz/Aureum_Front).

## Historial y alcance

El proyecto procede del trabajo colaborativo en [TheCrixS/Aureum_Back](https://github.com/TheCrixS/Aureum_Back). Se conservan autores y ramas, incluidas las versiones locales. `main` presenta la versión de `develop` con documentación para el portafolio; `archivo/main-original` conserva el contenido de la antigua rama principal.

El historial de esta copia se ha saneado para excluir bases de datos locales y credenciales. Los identificadores de los commits pueden diferir del repositorio de origen. `import.sql` contiene datos de ejemplo; no se incluye una copia de la base de datos ni registros locales. Esta publicación conserva el estado del proyecto; no certifica una revisión funcional completa ni su preparación para producción.
