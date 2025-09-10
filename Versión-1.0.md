# Sistema de Entrenamiento CABA

Sistema de gestión deportiva para la administración de torneos, equipos, árbitros y entrenadores. 

## Descripción del Proyecto

Aplicación web desarrollada con Spring Boot y Thymeleaf que permite la gestión completa de actividades deportivas, incluyendo la asignación de árbitros, organización de torneos, registro de equipos y seguimiento de entrenadores.

## Características Principales

- **Panel de Administración**: Gestión centralizada de todo el sistema
- **Gestión de Árbitros**: Registro, asignación y seguimiento de árbitros
- **Administración de Equipos**: Control de equipos participantes
- **Organización de Torneos**: Creación y gestión de competencias
- **Control de Entrenadores**: Registro y seguimiento de entrenadores
- **Reportes**: Estadísticas y reportes del sistema

## Tecnologías Utilizadas

- **Framework**: Spring Boot 3.x
- **Template Engine**: Thymeleaf
- **Base de Datos**: Spring Data JPA + H2
- **Frontend**: Bootstrap + css + html 
- **Seguridad**: Spring Security
- **Build Tool**: Maven

## Instalación

### Prerrequisitos

- Java 17 o superior
- Maven 3.6+
- Base de datos (H2 para desarrollo, MySQL/PostgreSQL para producción)

### Pasos de Instalación

1. Clonar el repositorio
2. Configurar application.properties
3. Compilar el proyecto
4. Ejecutar la aplicación
```bash
mvn spring-boot:run
```

La aplicación estará disponible en `http://localhost:8080`

## Funcionalidades por Módulo

### Panel de Administración
- Dashboard con estadísticas generales
- Gestión de usuarios y permisos
- Configuración del sistema
- Reportes y estadísticas

## Contribución

1. Fork del repositorio
2. Crear rama feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear Pull Request

## Contacto

- **Desarrollador**: [Tu nombre]
- **Email**: [tu-email@ejemplo.com]
- **Repositorio**: [URL del repositorio]

