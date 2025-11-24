# 📋 Historias de Usuario - Plataforma de Registro y Control de Eventos

Esta sección detalla las historias de usuario identificadas para la plataforma, numeradas con identificadores únicos (HUXXX) para su seguimiento y priorización.

---

## 🟣 Gestión de Eventos

| Identificador | Nombre de Actividad       | Descripción                                                                 |
|---------------|---------------------------|-----------------------------------------------------------------------------|
| HU001         | Registrar evento          | Como Organizador, quiero registrar un nuevo evento con nombre, fecha, lugar y capacidad máxima para publicarlo y permitir que los asistentes se inscriban. |
| HU002         | Editar evento             | Como Organizador, quiero editar los detalles de un evento (fecha, lugar, descripción) para actualizar la información si cambia antes de la fecha del evento. |
| HU003         | Eliminar evento           | Como Organizador, quiero eliminar un evento que ya no se realizará para evitar confusiones y liberar recursos del sistema. |
| HU004         | Ver mis eventos           | Como Organizador, quiero ver una lista de todos los eventos que he creado para gestionarlos fácilmente. |
| HU005         | Cambiar estado del evento | Como Organizador, quiero cambiar el estado de un evento (ej. “Programado”, “Cancelado”, “Finalizado”) para reflejar su situación real y notificar a los asistentes. |
| HU006         | Establecer capacidad máxima | Como Organizador, quiero establecer un límite de asistentes para un evento para controlar la logística y garantizar la seguridad. |

---

## 🟢 Gestión de Cuenta

| Identificador | Nombre de Actividad       | Descripción                                                                 |
|---------------|---------------------------|-----------------------------------------------------------------------------|
| HU007         | Registrarse en la plataforma | Como Usuario General, quiero registrarme con correo y contraseña para acceder a la plataforma y participar en eventos. |
| HU008         | Iniciar sesión            | Como Usuario Registrado, quiero iniciar sesión con mi correo y contraseña para acceder a mis funciones personales. |
| HU009         | Recuperar contraseña      | Como Usuario, quiero recuperar mi contraseña si la olvidé para volver a acceder a mi cuenta sin perder mis datos. |

---

## 🔵 Control y Seguimiento de Eventos

| Identificador | Nombre de Actividad       | Descripción                                                                 |
|---------------|---------------------------|-----------------------------------------------------------------------------|
| HU010         | Ver inscritos en evento   | Como Organizador, quiero ver la lista de personas inscritas en mi evento para planificar logística y enviar comunicaciones. |
| HU011         | Filtrar eventos por estado | Como Organizador, quiero filtrar mis eventos por estado (programado, cancelado, finalizado) para enfocarme en los que necesitan atención. |
| HU012         | Ver estadísticas generales | Como Organizador, quiero ver estadísticas generales (eventos creados, inscritos totales, asistencia promedio) para evaluar mi desempeño. |

---

## 🔷 Gestión de Inscripciones

| Identificador | Nombre de Actividad       | Descripción                                                                 |
|---------------|---------------------------|-----------------------------------------------------------------------------|
| HU013         | Buscar eventos            | Como Usuario General, quiero buscar eventos por nombre, categoría o ubicación para encontrar actividades que me interesen. |
| HU014         | Ver detalles del evento   | Como Usuario, quiero ver los detalles de un evento (fecha, lugar, descripción, cupos disponibles) antes de inscribirme. |
| HU015         | Inscribirse a evento      | Como Usuario, quiero inscribirme a un evento para confirmar mi participación y recibir notificaciones. |
| HU016         | Recibir confirmación de inscripción | Como Usuario, quiero recibir una confirmación (email o notificación) al inscribirme para tener registro de mi participación. |
| HU017         | Cancelar inscripción      | Como Usuario, quiero cancelar mi inscripción a un evento si ya no puedo asistir, para liberar el cupo. |
| HU018         | Ver mis eventos inscritos | Como Usuario, quiero ver una lista de los eventos a los que me he inscrito para organizar mi agenda. |
| HU019         | Ver cupo disponible       | Como Usuario, quiero ver cuántos cupos quedan disponibles en un evento para decidir si me inscribo o no. |
| HU020         | Ver estado de inscripción | Como Usuario, quiero ver el estado de mi inscripción (confirmada, pendiente, cancelada) para saber si estoy registrado. |
| HU021         | Ver historial de eventos asistidos | Como Usuario, quiero ver los eventos a los que he asistido para tener un registro personal. |
| HU022         | Filtrar eventos por lugar | Como Usuario, quiero filtrar eventos por ubicación (ciudad, barrio, centro) para encontrar opciones cercanas. |

---

## 🟡 Validaciones del Sistema

| Identificador | Nombre de Actividad       | Descripción                                                                 |
|---------------|---------------------------|-----------------------------------------------------------------------------|
| HU023         | Validar capacidad al inscribirse | Como Sistema, debo validar que haya cupos disponibles antes de permitir una inscripción para evitar sobreinscripciones. |
| HU024         | Evitar inscripciones duplicadas | Como Sistema, debo evitar que un usuario se inscriba más de una vez al mismo evento para mantener la integridad de los datos. |
| HU025         | Verificar estado del evento antes de permitir inscripción | Como Sistema, debo verificar que el evento esté en estado “Programado” antes de permitir nuevas inscripciones. |
| HU026         | Validar datos obligatorios antes de registrar o editar eventos | Como Sistema, debo validar que todos los campos obligatorios (nombre, fecha, lugar, capacidad) estén completos antes de guardar un evento. |
| HU027         | Actualizar cupos disponibles tras cada inscripción o cancelación | Como Sistema, debo actualizar automáticamente el número de cupos disponibles cuando alguien se inscribe o cancela. |

---

## 🟣 Notificaciones y Comunicación

| Identificador | Nombre de Actividad       | Descripción                                                                 |
|---------------|---------------------------|-----------------------------------------------------------------------------|
| HU028         | Mostrar notificación de evento | Como Usuario, quiero recibir una notificación en la plataforma cuando un evento al que me inscribí cambie de estado (ej. se cancela o se reprograma). |
| HU029         | Mostrar mensaje de confirmación al cancelar inscripción | Como Usuario, quiero ver un mensaje de confirmación cuando cancelo mi inscripción para estar seguro de que la acción se realizó. |
| HU030         | Enviar alerta a los asistentes cuando un evento cambia de estado | Como Sistema, debo enviar una alerta automática (email o push) a todos los inscritos cuando un evento cambie de estado (cancelado, reprogramado). |
| HU031         | Notificar al organizador cuando se alcance la capacidad máxima | Como Sistema, debo notificar al organizador cuando un evento alcance su capacidad máxima para que pueda tomar decisiones (abrir lista de espera, etc.). |