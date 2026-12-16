# Buscador y Evaluación Asíncrona de Avistamientos ("Aves de Chile" — Spring Boot)

Módulo backend y web desarrollado en **Java**, **Spring Boot** y **Spring Data JPA** sobre **MySQL** que extiende el sistema relacional de registro de aves para incorporar búsqueda dinámica en tiempo real y un sistema de calificación promedio mediante llamadas asíncronas.

---

## 🛠️ Stack Tecnológico

* **Backend y Persistencia:** Java 17+, Spring Boot, Spring Data JPA (Hibernate), MySQL, Maven.
* **Frontend y Comunicación Asíncrona:** Thymeleaf, HTML5, CSS3 (estándar W3C), JavaScript (ES6+, Fetch API).
* **Arquitectura:** Patrón en capas (`Controllers` $\rightarrow$ `Services` $\rightarrow$ `Repositories` $\rightarrow$ `Models`), separación de vistas SSR y endpoints REST (`ApiController`).

---

## ⚙️ Funcionalidades Principales

### 1. Buscador Dinámico con Resaltado de Coincidencias
Implementado mediante JavaScript (`search-bar.js`) conectado a la API REST del servidor (`ApiController`):
* Filtra avistamientos en tiempo real a medida que el usuario escribe, buscando coincidencias parciales por **nombre de ave**, **nombre de voluntario** o **comuna**.
* Despliega el detalle de cada registro (voluntario, fecha, especie, comuna y nota promedio) destacando visualmente los caracteres que coinciden con el patrón buscado.

### 2. Sistema de Evaluación y Recálculo Asíncrono de Promedios
* **Extensión del Modelo Relacional:** Incorporación de la entidad `Nota` (`tabla-nota.sql`) vinculada mediante clave foránea a `Avistamiento`, permitiendo múltiples evaluaciones por registro.
* **Integridad y Validación:** El servidor valida estrictamente que las calificaciones correspondan a números enteros en el rango $[1, 7]$ antes de persistirlas mediante `NotaRepository`.
* **Actualización en Vivo:** Al enviar una calificación desde la ventana modal (`modal.js`), el backend inserta el registro, recalcula el promedio actualizado y lo refleja inmediatamente en la interfaz sin recargar la página.

![Buscador y Evaluación de Avistamientos](docs/buscador.png)

---

## 🗂️ Estructura del Proyecto

```text
aves-springboot/
├── docs/
│   └── buscador.png                         # Captura de la interfaz de búsqueda y evaluación
├── sql/
│   ├── aves_chile.sql                       # Esquema base y datos iniciales de avistamientos
│   └── tabla-nota.sql                       # Script DDL para la tabla de calificaciones (nota)
└── springboot/
    ├── src/
    │   ├── main/
    │   │   ├── java/com/avistamientos/app/
    │   │   │   ├── controllers/             # Controladores web (AppController) y REST (ApiController)
    │   │   │   ├── models/                  # Entidades JPA (Avistamiento, Ave, Voluntario, Comuna, Region, Nota) y Repositorios
    │   │   │   ├── services/                # Lógica de negocio, filtrado y cálculo de promedios
    │   │   │   └── AvistamientosApplication.java
    │   │   └── resources/
    │   │       ├── static/                  # Hojas de estilo (css/) y lógica asíncrona (js/search-bar.js, js/modal.js)
    │   │       ├── templates/               # Vistas Thymeleaf (index.html y fragmentos)
    │   │       ├── application.properties   # Configuración de conexión JPA / MySQL
    │   │       └── schema.sql
    │   └── test/                            # Pruebas de contexto de Spring Boot
    ├── .env.example                         # Variables de entorno para credenciales de base de datos
    ├── mvnw / mvnw.cmd                      # Maven Wrapper
    └── pom.xml                              # Dependencias del proyecto
