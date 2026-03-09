
# 🎓 ForoHub

**ForoHub** es una API REST desarrollada con Spring Boot para la gestión de tópicos dentro de un foro de discusión.  
La aplicación permite crear, consultar, actualizar y eliminar tópicos (CRUD), implementando autenticación de usuarios, validaciones y persistencia de datos en una base de datos relacional.

El proyecto sigue una arquitectura en capas (Controller → Service → Repository) y buenas prácticas para el desarrollo de APIs backend en Java.

---

## 📐 Arquitectura

La aplicación está organizada en una arquitectura en capas:

Controller  
↓  
Service  
↓  
Repository  
↓  
Database  

- **Controller:** Manejo de endpoints REST y validación de solicitudes.
- **Service:** Implementación de la lógica de negocio.
- **Repository:** Acceso a datos mediante Spring Data JPA.
- **Entity:** Representación de las entidades persistentes en la base de datos.

---

## 🌟 Funcionalidades

- Crear nuevos tópicos
- Listar todos los tópicos registrados
- Consultar un tópico por ID
- Actualizar información de un tópico
- Eliminar tópicos
- Validación de datos de entrada
- Autenticación y autorización de usuarios

---

## 🛠 Tecnologías Utilizadas

- Java 11
- Spring Boot
- Spring Data JPA
- Spring Security
- Hibernate
- H2 Database (para desarrollo y pruebas)
- MySQL (para producción)
- Maven

---

## 🚀 Instalación y Ejecución

### Prerrequisitos

- JDK 11 o superior
- Maven
- MySQL (opcional para entorno de producción)

---

### Clonar repositorio

```bash
git clone https://github.com/tu-usuario/ForoHub.git
cd ForoHub