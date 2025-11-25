# 🚗 Plataforma de Registro y Control de Eventos

Este proyecto es una **API REST desarrollada en Spring Boot** que permite la gestión integral de eventos, desde su creación por parte de organizadores hasta la inscripción y seguimiento por parte de asistentes.

### 🎯 Objetivo
Facilitar el registro, control y monitoreo de eventos presenciales o virtuales, garantizando una experiencia segura, ágil y centrada en el usuario.

### 🛠️ Tecnologías utilizadas
- **Backend**: Spring Boot 3.5.8, Java 17  
- **Persistencia**: H2 Database (en memoria, para desarrollo y demostración)  
  *(Diseñado para migrar fácilmente a MongoDB Atlas en producción)*  
- **API**: RESTful, con validaciones, manejo de errores y códigos HTTP semánticos  
- **Pruebas**: Postman (endpoints documentados y funcionales)

### ✅ Funcionalidades implementadas
- Registro e inicio de sesión de usuarios (organizadores y asistentes)  
- Creación, consulta y actualización de eventos  
- Inscripción y cancelación de inscripciones  
- Gestión de cupos y estados de eventos  
- Validaciones de negocio (capacidad, duplicados, fechas, estados)

Este sistema demuestra un enfoque **metodológico, documentado y orientado a historias de usuario**, cumpliendo con los estándares académicos y buenas prácticas de desarrollo.