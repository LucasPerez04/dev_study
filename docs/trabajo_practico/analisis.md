# DevStudy — Entrega 2: Análisis

**Materia:** Ingeniería de Software · **Profesor:** Ing. Fernando Jose Lesme **Integrantes:** Luis Saucedo · Federico Arrua · Elias Salinas · Lucas Perez

> Este documento define **qué debe hacer DevStudy**, desde la perspectiva del negocio y del usuario, y sirve de base para el diseño técnico de la Entrega 3.

---

## 1. Distribución de responsabilidades

| Tópico | Responsable | Estado |
| --- | --- | --- |
| 2. Requisitos funcionales | **Lucas Perez** | Completo |
| 3. Requisitos no funcionales | Luis Saucedo | Pendiente |
| 4. Modelo de casos de uso | **Lucas Perez** | Completo |
| 5. Modelo de dominio | Federico Arrua | Pendiente |
| 6. Diagramas de comportamiento | Federico Arrua | Pendiente |
| 7. Prototipo de interfaz (mockups) | Elias Salinas | Pendiente |
| 8. Reglas del negocio | Luis Saucedo | Pendiente |
| 9. Matriz de trazabilidad | Elias Salinas | Pendiente |

### Convenciones comunes (para que todos usemos los mismos códigos)

- **Actores:** Estudiante, Docente, Administrador (según el glosario de la Entrega 1).
- **Identificadores:** `RF-xx` requisitos funcionales · `RNF-xx` no funcionales · `CU-xx` casos de uso · `RN-xx` reglas del negocio.
- **Prioridad:** **Alta** = imprescindible para la V1.0 · **Media** = importante · **Baja** = deseable.

---

## 2. Requisitos funcionales *(Lucas Perez)*

| ID | Requisito: el sistema deberá... | Prioridad | Criterio de verificación |
| --- | --- | --- | --- |
| RF-01 | Permitir el registro de usuarios con nombre, correo y contraseña. | Alta | Con datos válidos y correo no usado se crea una cuenta con rol Estudiante; un correo repetido es rechazado. |
| RF-02 | Permitir iniciar y cerrar sesión, y restablecer la contraseña por correo. | Alta | Credenciales correctas dan acceso al panel del rol; incorrectas, no; tras cerrar sesión no se accede a páginas protegidas. |
| RF-03 | Permitir al Administrador crear, editar y desactivar usuarios y asignarles rol. | Alta | Un usuario desactivado no puede iniciar sesión; el rol asignado determina las opciones visibles. |
| RF-04 | Permitir al Administrador crear, editar y archivar materias. | Alta | La materia creada aparece en el catálogo; una archivada deja de ofrecerse para inscripción. |
| RF-05 | Permitir al Administrador asignar docentes a una materia. | Alta | Solo los docentes asignados ven las opciones de publicación de esa materia. |
| RF-06 | Permitir al Estudiante inscribirse en materias activas. | Alta | Tras inscribirse accede al contenido de la materia; no puede inscribirse dos veces en la misma. |
| RF-07 | Permitir al Docente publicar material (título, descripción, tema, archivo o enlace). | Alta | El material publicado es visible para los inscriptos de esa materia. |
| RF-08 | Permitir al Docente editar o eliminar el material que publicó. | Media | Los cambios se reflejan de inmediato; la eliminación pide confirmación. |
| RF-09 | Permitir consultar y descargar el material organizado por materia y tema. | Alta | Solo usuarios inscriptos (o docentes de la materia) acceden al material. |
| RF-10 | Permitir buscar y filtrar material por materia, tema, tipo y palabra clave. | Media | Los resultados contienen solo material que cumple todos los filtros aplicados. |
| RF-11 | Permitir al Docente publicar ejercicios de programación (título, enunciado, tema, dificultad, fecha límite). | Alta | El ejercicio aparece a los inscriptos con su fecha límite. |
| RF-12 | Permitir al Estudiante entregar su resolución de un ejercicio (archivo o código). | Alta | La entrega queda registrada con fecha y hora y visible para el docente. |
| RF-13 | Permitir al Docente calificar una entrega y dejar retroalimentación. | Alta | El estudiante ve la calificación y los comentarios de su entrega. |
| RF-14 | Permitir al Estudiante marcar un material como completado. | Media | El material queda marcado y se refleja en el progreso de la materia. |
| RF-15 | Mostrar al Estudiante un panel de progreso por materia (avance, pendientes, calificaciones). | Alta | El panel coincide con los materiales completados y las entregas realizadas. |
| RF-16 | Mostrar al Docente el avance de sus estudiantes y las entregas pendientes de revisión. | Media | La lista de pendientes incluye todas las entregas sin evaluar de sus materias. |
| RF-17 | Permitir crear consultas en el foro de una materia (con tema asociado y fragmento de código). | Alta | La consulta aparece en el foro de esa materia. |
| RF-18 | Permitir a Estudiantes y Docentes responder consultas. | Alta | La respuesta se muestra bajo la consulta con autor y fecha. |
| RF-19 | Permitir marcar una respuesta como solución y cerrar la consulta (autor o Docente). | Baja | La consulta cerrada muestra la solución destacada y no admite nuevas respuestas. |
| RF-20 | Permitir al Docente y al Administrador ocultar o eliminar contenido inapropiado del foro. | Media | El contenido ocultado deja de mostrarse a los demás usuarios. |
| RF-21 | Enviar notificaciones internas (material nuevo, ejercicio nuevo, respuesta, evaluación). | Baja | El usuario ve la notificación al ingresar y puede marcarla como leída. |

**Fuera del alcance de la V1.0** *(propuesta, a validar con el grupo)*: chat en tiempo real, ejecución y corrección automática de código, autoevaluaciones con corrección automática, aplicación móvil nativa e integración con el sistema académico de la universidad.

---

## 3. Requisitos no funcionales *(Luis Saucedo)*

3. Requisitos no funcionales

Rendimiento

- RNF-01: El 95 % de las páginas carga en ≤ 3 s con conexión 4G.
- RNF-02: El 95 % de las peticiones a la API responde en ≤ 500 ms con 100 usuarios concurrentes.
- RNF-03: Un archivo de 10 MB se sube en ≤ 30 s con 10 Mbps.

Seguridad

- RNF-04: Las contraseñas se guardan con hash bcrypt (costo ≥ 10), nunca en texto plano.
- RNF-05: Toda comunicación usa HTTPS (TLS 1.2 o superior).
- RNF-06: Sesión con JWT que expira a las 2 h. Cada endpoint valida el rol (estudiante, docente, administrador).
- RNF-07: Consultas parametrizadas y validación de entradas contra inyección SQL y XSS. Los archivos se validan por tipo y tamaño.
- RNF-08: Bloqueo de 15 min tras 5 intentos fallidos de inicio de sesión.

Usabilidad

- RNF-09: Interfaz responsiva desde 360 px de ancho, en español.
- RNF-10: Un usuario nuevo completa el registro y accede a una materia en ≤ 5 min sin capacitación.
- RNF-11: Las funciones principales están a ≤ 3 clics desde el panel de inicio.
- RNF-12: Contraste de colores conforme a WCAG 2.1 nivel AA.

Disponibilidad

- RNF-13: Disponibilidad mensual ≥ 99 % (unas 7 h de caída tolerada).
- RNF-14: Respaldo diario de la base de datos con retención de 7 días (RPO 24 h, RTO 4 h).

Escalabilidad

- RNF-15: Soporta 500 usuarios registrados y 100 concurrentes sin degradar los tiempos de RNF-01 y RNF-02.
- RNF-16: Backend sin estado (stateless) para poder escalar horizontalmente. Listados paginados de 20 elementos.

Portabilidad

- RNF-17: Compatible con las 2 últimas versiones de Chrome, Firefox, Edge y Safari, en escritorio y móvil.
- RNF-18: Despliegue con Docker y configuración por variables de entorno, sin depender del sistema operativo


---

## 4. Modelo de casos de uso *(Lucas Perez)*

### 4.1 Diagrama de casos de uso

![Diagrama de casos de uso](../imagenes/casos_de_uso.svg)

**Nota:** todos los casos de uso, excepto CU-01 y CU-02, tienen como precondición una sesión iniciada con el rol indicado.

### 4.2 Resumen de casos de uso

| ID | Caso de uso | Actor(es) | RF cubiertos |
| --- | --- | --- | --- |
| CU-01 | Registrarse | Estudiante | RF-01 |
| CU-02 | Iniciar sesión | Todos | RF-02 |
| CU-03 | Gestionar usuarios y roles | Administrador | RF-03 |
| CU-04 | Gestionar materias y docentes | Administrador | RF-04, RF-05 |
| CU-05 | Inscribirse en una materia | Estudiante | RF-06 |
| CU-06 | Publicar material | Docente | RF-07, RF-08 |
| CU-07 | Consultar y descargar material | Estudiante, Docente | RF-09 |
| CU-08 | Buscar y filtrar material | Estudiante, Docente | RF-10 |
| CU-09 | Marcar material como completado | Estudiante | RF-14 |
| CU-10 | Publicar ejercicio | Docente | RF-11 |
| CU-11 | Entregar ejercicio | Estudiante | RF-12 |
| CU-12 | Evaluar entrega | Docente | RF-13 |
| CU-13 | Consultar progreso | Estudiante | RF-15 |
| CU-14 | Seguimiento del curso | Docente | RF-16 |
| CU-15 | Publicar consulta en el foro | Estudiante | RF-17 |
| CU-16 | Responder consulta | Estudiante, Docente | RF-18, RF-19 |
| CU-17 | Moderar foro | Docente, Administrador | RF-20 |
| CU-18 | Ver notificaciones | Estudiante, Docente | RF-21 |

### 4.3 Especificación detallada de los casos de uso principales

#### CU-02 — Iniciar sesión

- **Actores:** Estudiante, Docente, Administrador · **RF:** RF-02
- **Precondiciones:** el usuario tiene una cuenta activa.
- **Flujo principal:**
  1. El usuario abre la pantalla de inicio de sesión.
  2. Ingresa su correo y contraseña.
  3. El sistema valida las credenciales.
  4. El sistema inicia la sesión y muestra el panel correspondiente a su rol.
- **Flujos alternativos:**
  - *3a. Credenciales incorrectas:* el sistema muestra un mensaje genérico y vuelve al paso 2.
  - *3b. Cuenta desactivada:* el sistema informa que debe contactar al administrador.
  - *2a. Olvidó su contraseña:* solicita el restablecimiento; el sistema envía un enlace al correo registrado.
  - *4a. Cerrar sesión:* el usuario elige "Cerrar sesión" y el sistema invalida la sesión.
- **Postcondiciones:** hay una sesión activa asociada al rol del usuario (o la sesión fue cerrada).

#### CU-05 — Inscribirse en una materia

- **Actor:** Estudiante · **RF:** RF-06
- **Precondiciones:** sesión iniciada como Estudiante; existen materias activas.
- **Flujo principal:**
  1. El estudiante abre el catálogo de materias.
  2. El sistema lista las materias activas en las que aún no está inscripto.
  3. El estudiante elige una materia y selecciona "Inscribirme".
  4. El sistema registra la inscripción.
  5. El sistema confirma y la materia aparece en "Mis materias".
- **Flujos alternativos:**
  - *4a. La materia fue archivada mientras tanto:* el sistema informa el error y actualiza el catálogo.
  - *2a. No hay materias disponibles:* el sistema muestra un mensaje informativo.
- **Postcondiciones:** inscripción activa; el estudiante accede al material, ejercicios y foro de la materia, con progreso inicial en 0 %.

#### CU-06 — Publicar material

- **Actor:** Docente · **RF:** RF-07, RF-08
- **Precondiciones:** sesión iniciada como Docente asignado a la materia.
- **Flujo principal:**
  1. El docente entra a su materia y elige "Nuevo material".
  2. El sistema muestra el formulario (título, descripción, tema, archivo o enlace).
  3. El docente completa los datos y adjunta el archivo o enlace.
  4. El sistema valida los datos.
  5. El sistema publica el material, visible para los inscriptos.
  6. El sistema genera notificaciones (CU-18).
- **Flujos alternativos:**
  - *4a. Datos obligatorios faltantes o archivo con formato o tamaño no permitido:* el sistema indica el error y vuelve al paso 3.
  - *4b. Enlace con formato inválido:* el sistema lo rechaza y vuelve al paso 3.
  - *1a. Editar o eliminar material propio:* el docente selecciona un material suyo y lo modifica o lo elimina (con confirmación); el cambio se refleja de inmediato.
- **Postcondiciones:** el material queda disponible en la materia y tema; los inscriptos fueron notificados.

#### CU-07 — Consultar y descargar material

- **Actores:** Estudiante, Docente · **RF:** RF-09
- **Precondiciones:** sesión iniciada; el estudiante está inscripto en la materia (o el docente está asignado a ella).
- **Flujo principal:**
  1. El usuario abre "Mis materias" y elige una.
  2. El sistema muestra el material organizado por tema.
  3. El usuario selecciona un material.
  4. El sistema muestra su detalle y ofrece verlo o descargarlo.
  5. El usuario lo visualiza o lo descarga.
- **Flujos alternativos:**
  - *2a. La materia no tiene material:* el sistema informa que aún no hay contenido.
  - *3a. Buscar y filtrar:* se ejecuta CU-08 (extend).
  - *4a. Marcar como completado:* se ejecuta CU-09 (extend).
  - *5a. Archivo no disponible:* el sistema muestra un mensaje de error.
- **Postcondiciones:** el usuario accedió al material; no se modifican los datos del material.

#### CU-10 — Publicar ejercicio de programación

- **Actor:** Docente · **RF:** RF-11
- **Precondiciones:** sesión iniciada como Docente asignado a la materia.
- **Flujo principal:**
  1. El docente elige "Nuevo ejercicio" dentro de su materia.
  2. El sistema muestra el formulario (título, enunciado, tema, dificultad, fecha límite, archivos de apoyo opcionales).
  3. El docente completa y confirma.
  4. El sistema valida los datos.
  5. El sistema publica el ejercicio y notifica a los inscriptos.
- **Flujos alternativos:**
  - *4a. Datos faltantes o fecha límite anterior a la fecha actual:* el sistema indica el error y vuelve al paso 3.
- **Postcondiciones:** el ejercicio es visible y habilitado para recibir entregas hasta su fecha límite.

#### CU-11 — Entregar ejercicio

- **Actor:** Estudiante · **RF:** RF-12
- **Precondiciones:** sesión iniciada; inscripto en la materia; ejercicio publicado y dentro del plazo.
- **Flujo principal:**
  1. El estudiante abre el ejercicio desde su materia.
  2. El sistema muestra el enunciado, el estado de la entrega y la fecha límite.
  3. El estudiante elige "Entregar solución".
  4. Adjunta un archivo o pega su código y, opcionalmente, un comentario.
  5. El sistema valida y registra la entrega con fecha y hora.
  6. El sistema confirma y marca el estado como "Entregado".
- **Flujos alternativos:**
  - *5a. Fuera de plazo:* el sistema aplica la política de entregas tardías de la materia (a definir en las reglas del negocio).
  - *5b. Archivo con formato o tamaño no permitido:* el sistema indica el error y vuelve al paso 4.
  - *3a. Ya existe una entrega:* el sistema permite reemplazarla solo si aún no fue evaluada (a confirmar en las reglas del negocio).
- **Postcondiciones:** la entrega queda registrada y aparece en las pendientes de revisión del docente; el progreso del estudiante se actualiza.

#### CU-12 — Evaluar entrega y dar retroalimentación

- **Actor:** Docente · **RF:** RF-13
- **Precondiciones:** sesión iniciada como Docente de la materia; existe al menos una entrega sin evaluar.
- **Flujo principal:**
  1. El docente abre "Entregas pendientes".
  2. El sistema lista las entregas sin evaluar de sus materias.
  3. El docente selecciona una entrega y revisa la solución.
  4. Ingresa la calificación y sus comentarios.
  5. Confirma la evaluación.
  6. El sistema guarda el resultado, cambia el estado a "Evaluado" y notifica al estudiante.
- **Flujos alternativos:**
  - *4a. Calificación fuera del rango permitido:* el sistema la rechaza y vuelve al paso 4.
  - *4b. Solicitar corrección:* el docente devuelve la entrega con observaciones, sin calificar; queda como "Con observaciones" y el estudiante puede reenviarla.
- **Postcondiciones:** la evaluación es visible para el estudiante y se refleja en su progreso.

#### CU-13 — Consultar progreso académico

- **Actor:** Estudiante · **RF:** RF-15
- **Precondiciones:** sesión iniciada; inscripto en al menos una materia.
- **Flujo principal:**
  1. El estudiante abre "Mi progreso".
  2. El sistema muestra, por materia, el porcentaje de avance, los materiales completados, los ejercicios entregados y evaluados, y las calificaciones.
  3. El estudiante selecciona una materia.
  4. El sistema muestra los temas pendientes y las entregas próximas a vencer.
- **Flujos alternativos:**
  - *2a. Sin inscripciones:* el sistema invita a inscribirse en una materia (CU-05).
  - *4a. Materia sin contenido publicado:* el sistema muestra "Sin contenido" en lugar de un porcentaje.
- **Postcondiciones:** no se modifican datos.

#### CU-15 — Publicar consulta en el foro

- **Actor:** Estudiante · **RF:** RF-17
- **Precondiciones:** sesión iniciada; inscripto en la materia.
- **Flujo principal:**
  1. El estudiante abre el foro de la materia y elige "Nueva consulta".
  2. Completa título, descripción, tema asociado y, opcionalmente, un fragmento de código.
  3. El sistema valida los datos.
  4. El sistema publica la consulta y notifica a los docentes de la materia.
- **Flujos alternativos:**
  - *3a. Campos obligatorios vacíos:* el sistema indica los faltantes y vuelve al paso 2.
  - *2a. Hay consultas similares:* el sistema sugiere hilos existentes antes de publicar; el estudiante puede continuar igualmente.
- **Postcondiciones:** la consulta queda abierta y visible en el foro de la materia.

---

## 5. Modelo de dominio *(Federico Arrua)*

5.1 Descripción General

El modelo de dominio de **DevStudy** representa las principales entidades del sistema y las relaciones existentes entre ellas. Su propósito es describir conceptualmente la estructura de los datos del negocio sin entrar en detalles de implementación o tecnología.

---

## 5.2 Entidades del Dominio

### Usuario

Representa a cualquier persona que utiliza la plataforma.

**Atributos principales:**

- idUsuario
- nombre
- correo
- contraseña
- estado
- rol

**Observación:** Un usuario puede tener el rol de Estudiante, Docente o Administrador.

### Estudiante

Especialización de Usuario.

**Atributos adicionales:**

- fechaRegistro

**Responsabilidades:**

- Inscribirse en materias.
- Consultar materiales.
- Entregar ejercicios.
- Participar en foros.
- Consultar progreso académico.

### Docente

Especialización de Usuario.

**Atributos adicionales:**

- especialidad

**Responsabilidades:**

- Gestionar materiales.
- Publicar ejercicios.
- Evaluar entregas.
- Responder consultas.

### Administrador

Especialización de Usuario.

**Responsabilidades:**

- Gestionar usuarios.
- Gestionar materias.
- Asignar docentes.
- Moderar contenido.

### Materia

Representa una asignatura disponible dentro de la plataforma.

**Atributos principales:**

- idMateria
- nombre
- descripcion
- estado

### Inscripción

Representa la relación entre estudiante y materia.

**Atributos principales:**

- idInscripcion
- fechaInscripcion
- estado

### Material

Representa recursos académicos publicados por docentes.

**Atributos principales:**

- idMaterial
- titulo
- descripcion
- tema
- tipo
- urlArchivo
- fechaPublicacion

### Ejercicio

Representa una actividad práctica de programación.

**Atributos principales:**

- idEjercicio
- titulo
- enunciado
- tema
- dificultad
- fechaLimite

### Entrega

Representa la solución enviada por un estudiante para un ejercicio.

**Atributos principales:**

- idEntrega
- fechaHoraEntrega
- archivoAdjunto
- codigoFuente
- comentario
- estado

### Evaluación

Representa la corrección realizada por el docente.

**Atributos principales:**

- idEvaluacion
- calificacion
- retroalimentacion
- fechaEvaluacion

### Consulta

Representa una pregunta publicada dentro del foro académico.

**Atributos principales:**

- idConsulta
- titulo
- descripcion
- fragmentoCodigo
- fechaCreacion
- estado

### Respuesta

Representa una respuesta a una consulta del foro.

**Atributos principales:**

- idRespuesta
- contenido
- fechaRespuesta
- esSolucion

### Progreso

Representa el avance académico de un estudiante en una materia.

**Atributos principales:**

- idProgreso
- porcentajeAvance
- materialesCompletados
- ejerciciosEntregados
- ejerciciosEvaluados

### Notificación

Representa avisos generados por el sistema.

**Atributos principales:**

- idNotificacion
- mensaje
- fechaEnvio
- leida

---

## 5.3 Relaciones del Modelo de Dominio

| Entidad 1 | Relación | Entidad 2 |
|------------|------------|------------|
| Usuario | se especializa en | Estudiante |
| Usuario | se especializa en | Docente |
| Usuario | se especializa en | Administrador |
| Estudiante | realiza | Inscripción |
| Materia | posee | Inscripción |
| Docente | imparte | Materia |
| Materia | contiene | Material |
| Materia | contiene | Ejercicio |
| Materia | contiene | Consulta |
| Estudiante | realiza | Entrega |
| Ejercicio | recibe | Entrega |
| Entrega | genera | Evaluación |
| Docente | realiza | Evaluación |
| Consulta | posee | Respuesta |
| Usuario | publica | Consulta |
| Usuario | publica | Respuesta |
| Estudiante | posee | Progreso |
| Materia | posee | Progreso |
| Usuario | recibe | Notificación |

---

## 5.4 Diagrama Conceptual de Clases

```text
Usuario
│
├── Estudiante
├── Docente
└── Administrador

Estudiante -----< Inscripción >----- Materia
                     |
                     |
                  Progreso

Materia -----< Material

Materia -----< Ejercicio -----< Entrega ----- Evaluación

Materia -----< Consulta -----< Respuesta

Usuario -----< Notificación

Docente ----- Publica -----> Material
Docente ----- Publica -----> Ejercicio

Estudiante -----> Consulta
Estudiante -----> Respuesta

Docente -------> Respuesta
```

## 6. Diagramas de comportamiento *(Federico Arrua)*

## 6.1 Diagrama de Secuencia - CU-06 Publicar Material

```text
Docente -> Sistema : Seleccionar "Nuevo Material"

Sistema -> Docente : Mostrar formulario

Docente -> Sistema : Completar datos y adjuntar archivo

Sistema -> Sistema : Validar datos

alt Datos válidos

    Sistema -> Base de Datos : Guardar material

    Base de Datos -> Sistema : Confirmación

    Sistema -> Sistema : Generar notificaciones

    Sistema -> Estudiantes : Notificar nuevo material

    Sistema -> Docente : Confirmar publicación

else Datos inválidos

    Sistema -> Docente : Mostrar error

end
```

---

## 6.2 Diagrama de Secuencia - CU-11 Entregar Ejercicio

```text
Estudiante -> Sistema : Abrir ejercicio

Sistema -> Estudiante : Mostrar enunciado

Estudiante -> Sistema : Subir solución

Sistema -> Sistema : Validar entrega

alt Entrega válida

    Sistema -> Base de Datos : Registrar entrega

    Base de Datos -> Sistema : Confirmar

    Sistema -> Estudiante : Entrega registrada

else Entrega inválida

    Sistema -> Estudiante : Mostrar error

end
```

---

## 6.3 Diagrama de Secuencia - CU-12 Evaluar Entrega

```text
Docente -> Sistema : Ver entregas pendientes

Sistema -> Docente : Mostrar lista

Docente -> Sistema : Seleccionar entrega

Sistema -> Docente : Mostrar solución

Docente -> Sistema : Ingresar nota y comentarios

Sistema -> Base de Datos : Guardar evaluación

Base de Datos -> Sistema : Confirmación

Sistema -> Estudiante : Notificar evaluación

Sistema -> Docente : Confirmar evaluación
```

---

## 6.4 Diagrama de Secuencia - CU-15 y CU-16 Foro Académico

```text
Estudiante -> Sistema : Crear consulta

Sistema -> Base de Datos : Guardar consulta

Base de Datos -> Sistema : Confirmación

Sistema -> Docentes : Notificar nueva consulta

Docente -> Sistema : Responder consulta

Sistema -> Base de Datos : Guardar respuesta

Base de Datos -> Sistema : Confirmación

Sistema -> Estudiante : Notificar respuesta

Estudiante -> Sistema : Marcar respuesta como solución

Sistema -> Base de Datos : Actualizar estado

Sistema -> Usuario : Consulta cerrada
```

## 7. Prototipo de interfaz (mockups) *(Elias Salinas)*

# dev_study — Wireframes

Este documento reúne los **wireframes estructurales** para las 7 pantallas principales de **dev_study**, definidos a partir de los casos de uso del sistema
---

## 1. Inicio de sesión (Login)

```text
+--------------------------------------------------+
|                   [ X LOGO X ]                   |
|                    dev_study                     |
|      Plataforma de Aprendizaje y Programación    |
+--------------------------------------------------+
|  SELECCIONA TU ROL:                              |
|  [ (*) Estudiante ]    [ ( ) Docente ]           |
|                                                  |
|  Correo institucional:                           |
|  [ nombre@devstudy.edu                        ]  |
|                                                  |
|  Contraseña:                 ¿Olvidaste clave?   |
|  [ ••••••••••                                 ]  |
|                                                  |
|  [x] Recordar sesión               [SSL_AUTH]    |
|                                                  |
|  [          INGRESAR A DEV_STUDY  ->          ]  |
+--------------------------------------------------+
```

---

## 2. Panel del estudiante (Mis materias y progreso)

```text
+---------------+--------------------------------------------------+
|  dev_study    |  [ PANEL DEL ESTUDIANTE ]                        |
|  [MENÚ]       |  ¡Hola, Lucas!                   [ 74% ] [  3  ] |
|  > 1. Login   |  2 entregas pendientes           Global  Cursos  |
|  * 2. Panel   +--------------------------------------------------+
|  > 3. Materia |  MIS MATERIAS (Semestre 2026-2)                  |
|  > 4. Tarea   |  +--------------+ +--------------+ +-----------+ |
|  > 5. Docente |  | [ X IMG X ]  | | [ X IMG X ]  | | [X IMG X] | |
|  > 6. Foro    |  | Algoritmos   | | Redes        | | Ing. Soft | |
|  > 7. Admin   |  | [/////.] 85% | | [////..] 62% | | [////]75% | |
|               |  | [ CONTINUAR] | | [ VER ]      | | [ VER ]   | |
|               |  +--------------+ +--------------+ +-----------+ |
|               +--------------------------------------------------+
|               |  PRÓXIMAS ENTREGAS                               |
|               |  • Práctica 4: Árbol BST (Mañana)  [ ENTREGAR ]  |
|               |  • Lab: Subnetting IPv4 (Viernes)  [ CONSIGNA ]  |
+---------------+--------------------------------------------------+
```

---

## 3. Vista de materia

```text
+------------------------------------------------------------------+
| <- Volver a Mis materias                 [ FORO DE LA MATERIA ]  |
| Algoritmos y Estructuras de Datos (ALG-204)                      |
+------------------------------------------------------------------+
|  MÓDULO 1: Complejidad y Recursividad              [COMPLETADO]  |
|  (v) Lección 1.1: Notación Big-O (24 min)             [Repasar]  |
|  [PDF] Guía de ejercicios resueltos                 [Descargar]  |
+------------------------------------------------------------------+
|  MÓDULO 2: Árboles y Grafos                          [EN CURSO]  |
|  (>) Lección 2.1: Recorridos DFS y BFS (32 min)     [Ver clase]  |
|  [PDF] Presentación: Árboles BST                    [Descargar]  |
|  </> Práctica 4: Implementación de BST        [ABRIR EJERCICIO]  |
+------------------------------------------------------------------+
```

---

## 4. Detalle de ejercicio y entrega

```text
+----------------------------------------+-------------------------+
| <- Volver a Algoritmos                 | [Estado: Pendiente]     |
| Práctica 4: Árbol Binario (BST)        |                         |
+----------------------------------------+-------------------------+
| CONSIGNA (20 pts | Python 3)           | TU ENTREGA              |
| Implemente la clase ArbolBST con       | +---------------------+ |
| insertar(), buscar() e in-order.       | |     [ X AREA X ]    | |
| • Manejar árbol vacío                  | |  Subir .py o .zip   | |
| • Sin valores duplicados               | | [SELECCIONAR ARCH.] | |
+----------------------------------------+ +---------------------+ |
| EDITOR DE CÓDIGO (solucion_bst.py)     |                         |
| +------------------------------------+ | [   ENVIAR ENTREGA  ] |
| | class ArbolBST:                    | |                         |
| |     def insertar(self, valor):     | |                         |
| |         pass                       | |                         |
| +------------------------------------+ |                         |
+----------------------------------------+-------------------------+
```

---

## 5. Panel docente (Entregas pendientes)

```text
+------------------------------------------------------------------+
| Entregas pendientes      [Materia: Todas v]  [Estado: Todos v]   |
+---------------+------------+-----------------+-----------+-------+
| Estudiante    | Materia    | Ejercicio       | Estado    |Acción |
+---------------+------------+-----------------+-----------+-------+
| Lucas Paredes | Algoritmos | Práctica 4: BST | Pendiente |[Nota] |
| Sofía Villalba| Redes      | Lab Subnetting  | Pendiente |[Nota] |
| Mateo Acosta  | Ing. Soft  | Diagrama UML    | Calific.  |[Ver]  |
+---------------+------------+-----------------+-----------+-------+
```

---

## 6. Foro de discusión

```text
+------------------------------------------------------------------+
| Foro de consultas                            [ + NUEVA PREGUNTA] |
| Filtros: [Todas]  [Algoritmos]  [Redes]  [Ing. Software]         |
+------------------------------------------------------------------+
| [Algoritmos]                                       Hace 2 horas  |
| ¿Diferencia práctica entre DFS y BFS en grafos densos?           |
| Estoy resolviendo la guía 2 y no me queda claro cuándo usar cola |
| Por: Ana Torres                                    3 respuestas  |
+------------------------------------------------------------------+
| [Redes]                                                    Ayer  |
| Error de máscara de subred al configurar router en Packet Tracer |
| Por: Jorge Rojas                                   5 respuestas  |
+------------------------------------------------------------------+
```

---

## 7. Administración

```text
+------------------------------------------------------------------+
| Administración de dev_study                    [ + CREAR MATERIA]|
+----------------------+----------------------+--------------------+
| USUARIOS ACTIVOS     | ENTREGAS TOTALES     | MATERIAS ACTIVAS   |
| 1,284 (+12%)         | 4,920 (98% a tiempo) | 24 (18 docentes)   |
+----------------------+----------------------+--------------------+
| GESTIÓN DE USUARIOS Y ROLES                                      |
+-----------------+---------------------------+-----------+--------+
| Nombre          | Correo                    | Rol       | Estado |
+-----------------+---------------------------+-----------+--------+
| Carlos Mendoza  | c.mendoza@devstudy.edu    | Docente   | Activo |
| Lucas Paredes   | lucas.paredes@devstudy.edu| Estudiante| Activo |
| Elena Navarro   | e.navarro@devstudy.edu    | Admin     | Activo |
+-----------------+---------------------------+-----------+--------+
```

---

## 8. Reglas del negocio *(Luis Saucedo)*

- RN-01 Entregas tardías: Se aceptan hasta 48 h después del vencimiento y quedan marcadas como "Tardía". El docente aplica una penalización de 10 % por día de atraso (configurable por ejercicio) o puede desactivar las entregas tardías. Pasado el plazo extra, la entrega se bloquea.
- RN-02 Reenvío: El estudiante puede reenviar hasta 3 veces mientras la entrega no esté calificada y esté dentro del plazo. Se guarda el historial y se evalúa solo la última versión. Una vez calificada, solo el docente puede habilitar un nuevo reenvío.
- *RN-03 Calificación:* Escala de 0 a 100 con valores enteros, y aprobación con 60 o más. La nota puede ir acompañada de un comentario. Si tu universidad usa otra escala (por ejemplo 1 a 5), solo hay que cambiar este rango.
- *RN-04 Archivos:*
  - Formatos permitidos: PDF, DOCX, TXT, ZIP, PNG, JPG y archivos de código (.py, .js, .java, .c, .cpp, .html, .css, .sql).
  - Máximo de 10 MB por archivo y 5 archivos por entrega.
  - Se bloquean ejecutables (.exe, .bat, .sh, .msi).
  - El material de estudio del docente admite hasta 50 MB, y los videos se comparten por enlace externo.
- *RN-05 Porcentaje de avance:* avance = (elementos completados ÷ elementos obligatorios publicados) × 100, redondeado al entero.
  - Un material cuenta como completado cuando el estudiante lo marca (CU-09).
  - Un ejercicio cuenta como completado cuando tiene una entrega enviada.
  - Los elementos opcionales no cuentan.
  - El porcentaje se recalcula al publicarse un elemento nuevo.
  - Ejemplo: 6 de 8 elementos completados es 75 %.

---

## 9. Matriz de trazabilidad *(Elias Salinas)*

# Matriz de Trazabilidad — dev_study

Relación entre los Requerimientos Funcionales (**RF-01…RF-21**) y los Casos de Uso (**CU-01…CU-18**) definidos en la **Tabla 4.2**.

## 1. Matriz de Trazabilidad Directa (RF → CU)

| ID RF | Caso de uso asociado | Nombre del Caso de uso | Actor(es) | Pantalla / Módulo en dev_study | 
| ----- | ----- | ----- | ----- | ----- | 
| **RF-01** | **CU-01** | Registrarse | Estudiante | Inicio de sesión (Registro) | 
| **RF-02** | **CU-02** | Iniciar sesión | Todos | Inicio de sesión | 
| **RF-03** | **CU-03** | Gestionar usuarios y roles | Administrador | Administración | 
| **RF-04** | **CU-04** | Gestionar materias y docentes | Administrador | Administración | 
| **RF-05** | **CU-04** | Gestionar materias y docentes | Administrador | Administración | 
| **RF-06** | **CU-05** | Inscribirse en una materia | Estudiante | Panel del estudiante | 
| **RF-07** | **CU-06** | Publicar material | Docente | Vista de materia | 
| **RF-08** | **CU-06** | Publicar material | Docente | Vista de materia | 
| **RF-09** | **CU-07** | Consultar y descargar material | Estudiante, Docente | Vista de  | materia | 
| **RF-10** | **CU-08** | Buscar y filtrar material | Estudiante, Docente | Vista de materia | 
| **RF-11** | **CU-10** | Publicar ejercicio | Docente | Vista de materia / Panel docente | 
| **RF-12** | **CU-11** | Entregar ejercicio | Estudiante | Detalle de ejercicio y entrega | 
| **RF-13** | **CU-12** | Evaluar entrega | Docente | Panel docente (Entregas pendientes) | 
| **RF-14** | **CU-09** | Marcar material como completado | Estudiante | Vista de materia | 
| **RF-15** | **CU-13** | Consultar progreso | Estudiante | Panel del estudiante | 
| **RF-16** | **CU-14** | Seguimiento del curso | Docente | Panel docente | 
| **RF-17** | **CU-15** | Publicar consulta en el foro | Estudiante | Foro | 
| **RF-18** | **CU-16** | Responder consulta | Estudiante, Docente | Foro | 
| **RF-19** | **CU-16** | Responder consulta | Estudiante, Docente | Foro | 
| **RF-20** | **CU-17** | Moderar foro | Docente, Administrador | Foro / Administración | 
| **RF-21** | **CU-18** | Ver notificaciones | Estudiante, Docente | Barra superior / Notificaciones | 

## 2. Matriz de Trazabilidad Cruzada (RF × CU)

| RF \\ CU | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **RF-01** | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-02** |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-03** |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-04** |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-05** |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-06** |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-07** |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-08** |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-09** |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  | 
| **RF-10** |  |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  | 
| **RF-11** |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  | 
| **RF-12** |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  |  | 
| **RF-13** |  |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  | 
| **RF-14** |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  | 
| **RF-15** |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  | 
| **RF-16** |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  | 
| **RF-17** |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  |  | 
| **RF-18** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  | 
| **RF-19** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  | 
| **RF-20** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  | 
| **RF-21** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X | 

## 3. Verificación de Cobertura

* **Cobertura de RF:** 21 de 21 requerimientos funcionales (**100%**) trazados a al menos un caso de uso.

* **Cobertura de CU:** 18 de 18 casos de uso (**100%**) respaldan al menos un requerimiento funcional.
