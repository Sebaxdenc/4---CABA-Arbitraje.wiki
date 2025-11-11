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
- Clima y temperatura, usando la API de https://open-meteo.com/ se ofrecen metricas del clima para los partidos futuros y pasados

## Tecnologías Utilizadas

- **Framework**: Spring Boot 
- **Template Engine**: Thymeleaf
- **Base de Datos**: Spring Data JPA + H2
- **Frontend**: Bootstrap + css + html 
- **Seguridad**: Spring Security
- **Build Tool**: Maven

## Instalación

### Prerrequisitos

- Java 17 o superior
- Maven 3.6+
- Base de datos (H2)

### Pasos de Instalación

1. Clonar el repositorio
2. Configurar application.properties
3. Compilar el proyecto
4. Ejecutar la aplicación
```bash
mvn spring-boot:run
```

La aplicación estará disponible en `http://localhost:8080`

## Despliegue
La app está desplegada usando AWS en la direccion: http://44.210.108.213:8080. Puede usarse docker en el repo: niosto602/spring-arbitros  
tambien se desarrollo una API en ExpressJS disponible en http://44.210.108.213:3000. Repo de docker: niosto602/arbitros-api y el codigo está en el repositorio de github: https://github.com/niosto/Arbitros-API-REST  

## Contribución

1. Fork del repositorio
2. Crear rama feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear Pull Request

## Contacto

- [Nicolás Ospina](https://github.com/niosto)
- [Sebastián Medina](https://github.com/Sebaxdenc)
- [Sara López](https://github.com/slopma)
- [Paula Llanos](https://github.com/kirbchy)

