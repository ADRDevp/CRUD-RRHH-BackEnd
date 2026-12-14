# ⚙️ CRUD RRHH — BackEnd API

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![REST API](https://img.shields.io/badge/REST-API-02569B?style=for-the-badge&logo=fastapi&logoColor=white)
![SQL](https://img.shields.io/badge/Database-SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

API RESTful para la gestión integral de Recursos Humanos (empleados, departamentos, cargos y estados laborales). Diseñada bajo arquitectura en capas para alimentar el cliente web [`CRUD-RRHH-FrontEnd`](https://github.com/ADRDevp/CRUD-RRHH-FrontEnd).

---

## 📐 Arquitectura del Sistema

El servicio expone endpoints JSON estructurados con validación de entrada, manejo centralizado de excepciones y persistencia relacional:

```mermaid
flowchart LR
    Client[🖥️ CRUD-RRHH-FrontEnd\nReact SPA] -->|HTTP / JSON REST| Controller[🌐 Controllers\nValidación DTO & CORS]
    Controller --> Service[⚙️ Service Layer\nReglas de Negocio]
    Service --> Repo[🗄️ Repository / JPA\nAcceso a Datos]
    Repo --> DB[(🛢️ Base de Datos\nRelacional SQL)]
```

### Funcionalidades principales
* **Gestión de Empleados (CRUD completo):** Registro, consulta individual y paginada, actualización de datos personales/salariales y baja lógica o física.
* **Administración de Departamentos y Cargos:** Organización estructural de áreas y asignación relacional con empleados.
* **Búsqueda y Filtrado:** Consultas por nombre, departamento, cargo o estado activo/inactivo.
* **Validación y Manejo de Errores:** Respuestas HTTP estandarizadas (`200`, `201`, `400`, `404`, `409`) con mensajes descriptivos ante datos inválidos o registros duplicados.
* **Configuración CORS:** Habilitada para la comunicación segura con el entorno de desarrollo y producción del frontend.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Lenguaje / Runtime** | Java 17+ | Desarrollo tipado orientado a objetos |
| **Framework** | Spring Boot (Web, Validation) | Exposición de API REST y configuración |
| **Persistencia** | Spring Data JPA / Hibernate | Mapeo objeto-relacional (ORM) y repositorios |
| **Base de Datos** | MySQL / MariaDB / PostgreSQL / SQL Server | Almacenamiento relacional transaccional |
| **Build Tool** | Maven | Gestión de dependencias y empaquetado |

---

## 📂 Estructura del Proyecto

```text
CRUD-RRHH-BackEnd/
├── src/
│   ├── main/
│   │   ├── java/com/adrdevp/rrhh/
│   │   │   ├── config/         # Configuración CORS y seguridad
│   │   │   ├── controller/     # Controladores REST (@RestController)
│   │   │   ├── dto/            # Objetos de transferencia y validaciones
│   │   │   ├── exception/      # Manejador global de excepciones
│   │   │   ├── model/          # Entidades JPA (@Entity)
│   │   │   ├── repository/     # Interfaces de acceso a datos
│   │   │   └── service/        # Lógica de negocio
│   │   └── resources/
│   │       └── application.properties
│   └── test/                   # Pruebas unitarias y de integración
├── pom.xml
└── README.md
```

---

## 📋 Requisitos Previos

* **JDK 17** o superior instalado
* **Maven 3.8+** (o uso del wrapper `./mvnw` incluido en el proyecto)
* Instancia activa de motor de base de datos SQL (local o en la nube)

---

## ⚙️ Configuración y Variables de Entorno

Configura las credenciales de conexión en `src/main/resources/application.properties` o mediante variables de entorno del sistema:

```properties
# Puerto del servidor
server.port=8080

# Conexión a Base de Datos (ajustar driver y URL según motor SQL)
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/rrhh_db}
spring.datasource.username=${DB_USER:root}
spring.datasource.password=${DB_PASSWORD:tu_password}

# Hibernate / JPA
spring.jpa.hibernate.auto=update
spring.jpa.show-sql=false

# Origen permitido para CORS (URL del FrontEnd)
app.cors.allowed-origins=${CLIENT_ORIGIN:http://localhost:5173}
```

---

## 🔨 Guía de Build e Instalación Local

### 1. Clonar el repositorio
```bash
git clone [https://github.com/ADRDevp/CRUD-RRHH-BackEnd.git](https://github.com/ADRDevp/CRUD-RRHH-BackEnd.git)
cd CRUD-RRHH-BackEnd
```

### 2. Compilar y generar el artefacto (Build)
Ejecuta Maven para descargar dependencias, correr pruebas y empaquetar el `.jar` de producción:

```bash
# Usando Maven Wrapper (Linux/macOS)
./mvnw clean package

# Usando Maven Wrapper (Windows PowerShell)
.\mvnw.cmd clean package
```
*(Si deseas omitir los tests durante el empaquetado rápido, añade `-DskipTests`).*

### 3. Ejecutar la aplicación
* **En modo desarrollo:**
  ```bash
  ./mvnw spring-boot:run
  ```
* **Desde el build compilado (`.jar`):**
  ```bash
  java -jar target/*.jar
  ```

La API quedará disponible por defecto en `http://localhost:8080`.

---

## 📡 Endpoints Principales

| Método | Endpoint | Descripción | Código Éxito |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/empleados` | Lista todos los empleados (soporta filtros/paginación) | `200 OK` |
| `GET` | `/api/empleados/{id}` | Obtiene el detalle de un empleado por ID | `200 OK` |
| `POST` | `/api/empleados` | Registra un nuevo empleado | `201 Created` |
| `PUT` | `/api/empleados/{id}` | Actualiza los datos de un empleado existente | `200 OK` |
| `DELETE` | `/api/empleados/{id}` | Elimina o desactiva un empleado | `204 No Content` |
| `GET` | `/api/departamentos` | Lista los departamentos disponibles | `200 OK` |
| `POST` | `/api/departamentos` | Crea un nuevo departamento | `201 Created` |

---

## 🔗 Repositorio Relacionado

* **Cliente Web (FrontEnd):** [ADRDevp/CRUD-RRHH-FrontEnd](https://github.com/ADRDevp/CRUD-RRHH-FrontEnd)

---

## 👤 Autor

**Gabriel Mejía** — [@ADRDevp](https://github.com/ADRDevp)
<img width="1919" height="662" alt="Screenshot 2026-11-17 132738" src="https://github.com/user-attachments/assets/d6bd8041-349e-4a13-a12b-208fccc9ba59" />
