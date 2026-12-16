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

- **Actores:** Estudiante y Administrador.
- **Identificadores:** `RF-xx` requisitos funcionales · `RNF-xx` no funcionales · `CU-xx` casos de uso · `RN-xx` reglas del negocio.
- **Prioridad:** **Alta** = imprescindible para la V1.0 · **Media** = importante · **Baja** = deseable.

---

## 2. Requisitos funcionales *(Lucas Perez)*

DevStudy es una plataforma donde los estudiantes **practican programación por su cuenta**. Cada ejercicio se corrige automáticamente con casos de prueba y el estudiante gana o pierde puntos según lo que logra. No gestiona notas oficiales, asistencia ni inscripciones, que corresponden al portal institucional.

| ID | Requisito: el sistema deberá... | Prioridad | Criterio de verificación |
| --- | --- | --- | --- |
| RF-01 | Permitir el registro de usuarios con nombre, correo y contraseña. | Alta | Con datos válidos y correo no usado se crea una cuenta con rol Estudiante; un correo repetido es rechazado. |
| RF-02 | Permitir iniciar y cerrar sesión, y restablecer la contraseña por correo. | Alta | Credenciales correctas dan acceso; incorrectas, no; tras cerrar sesión no se accede a páginas protegidas. |
| RF-03 | Permitir al Administrador consultar, desactivar y reactivar usuarios. | Media | Un usuario desactivado no puede iniciar sesión. |
| RF-04 | Permitir al Administrador gestionar temas y su material de estudio. | Alta | El tema y el material creados aparecen en el catálogo; un tema archivado deja de mostrarse. |
| RF-05 | Permitir al Administrador publicar ejercicios con enunciado, dificultad, lenguaje, código inicial, casos de prueba, pistas y solución modelo. | Alta | Un ejercicio solo se publica si su solución modelo pasa todos sus casos de prueba. |
| RF-06 | Permitir al Estudiante explorar y filtrar los ejercicios por tema, dificultad y estado (sin empezar, en curso, resuelto). | Alta | Los resultados cumplen todos los filtros y cada ejercicio muestra su estado actual para ese estudiante. |
| RF-07 | Permitir al Estudiante escribir su solución en un editor de código dentro del navegador. | Alta | El editor carga el código inicial o el último intento del estudiante. |
| RF-08 | Ejecutar la solución contra los casos de prueba en un entorno aislado y mostrar el resultado de cada caso. | Alta | Con una solución correcta todos los casos figuran como aprobados; con una incorrecta, los fallidos se indican. |
| RF-09 | Registrar cada intento (código, fecha y resultado). | Alta | Todo intento evaluado aparece en el historial del estudiante. |
| RF-10 | Otorgar o descontar puntos según el resultado, según el sistema de puntos definido. | Alta | Los puntos acreditados coinciden con la tabla de puntaje; un ejercicio solo otorga puntos la primera vez que se resuelve. |
| RF-11 | Permitir pedir pistas, con un costo en puntos. | Media | Antes de mostrar la pista el sistema informa el costo; tras confirmarla, el costo se aplica al ejercicio. |
| RF-12 | Permitir ver la solución modelo de un ejercicio. | Media | Si el ejercicio aún no fue resuelto, el sistema avisa que no otorgará puntos y exige confirmación. |
| RF-13 | Mostrar al Estudiante un panel de progreso con puntos totales, nivel, avance por tema e historial de intentos. | Alta | Los datos del panel coinciden con los intentos y puntos registrados. |
| RF-14 | Mostrar un ranking de estudiantes por puntos. | Baja | El ranking ordena de mayor a menor puntaje y solo incluye a quienes aceptaron participar. |
| RF-15 | Permitir consultar el material de estudio de cada tema y marcarlo como visto. | Media | El material marcado se refleja en el progreso y suma puntos una sola vez. |
| RF-16 | Permitir crear consultas en el foro, asociadas a un ejercicio o tema, con fragmento de código. | Media | La consulta aparece en el foro de ese ejercicio o tema. |
| RF-17 | Permitir responder consultas y marcar una respuesta como solución. | Media | La respuesta marcada se destaca y su autor recibe los puntos correspondientes. |
| RF-18 | Permitir al Administrador ocultar o eliminar contenido inapropiado del foro. | Media | El contenido ocultado deja de mostrarse a los demás usuarios. |
| RF-19 | Enviar notificaciones internas (respuesta a una consulta, cambio de nivel). | Baja | El usuario ve la notificación al ingresar y puede marcarla como leída. |

### 2.1 Sistema de puntos *(propuesta base; los valores los formaliza el apartado de reglas del negocio)*

| Evento | Puntos |
| --- | --- |
| Ejercicio resuelto (pasa todos los casos de prueba) | Fácil +10 · Media +20 · Difícil +30 |
| Resuelto al primer intento | +5 de bonus |
| Cada intento fallido antes de resolverlo | −1 sobre el puntaje de ese ejercicio |
| Cada pista usada | −3 sobre el puntaje de ese ejercicio |
| Ver la solución modelo antes de resolverlo | El ejercicio no otorga puntos |
| Marcar un material como visto (una vez) | +2 |
| Respuesta propia marcada como solución en el foro | +10 |

El puntaje de un ejercicio nunca baja del 50 % de su valor base, y los puntos totales del estudiante nunca son negativos.

**Fuera del alcance de la V1.0** *(propuesta, a validar con el grupo)*: notas oficiales, asistencia, inscripción formal y pagos (los cubre el portal institucional); revisión de entregas por docentes; chat en tiempo real; aplicación móvil nativa.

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

![Diagrama de casos de uso](../imagenes/casos_de_usoo.svg)

**Nota:** todos los casos de uso, excepto CU-01 y CU-02, tienen como precondición una sesión iniciada con el rol indicado. CU-08 lo ejecuta el sistema (include de CU-07) y no tiene actor directo.

### 4.2 Resumen de casos de uso

| ID | Caso de uso | Actor(es) | RF cubiertos |
| --- | --- | --- | --- |
| CU-01 | Registrarse | Estudiante | RF-01 |
| CU-02 | Iniciar sesión | Estudiante, Administrador | RF-02 |
| CU-03 | Gestionar usuarios | Administrador | RF-03 |
| CU-04 | Gestionar temas y material | Administrador | RF-04 |
| CU-05 | Gestionar ejercicios y casos de prueba | Administrador | RF-05 |
| CU-06 | Explorar ejercicios | Estudiante | RF-06 |
| CU-07 | Resolver ejercicio | Estudiante | RF-07 |
| CU-08 | Evaluar solución automáticamente | Sistema (include de CU-07) | RF-08, RF-09, RF-10 |
| CU-09 | Pedir pista | Estudiante (extend de CU-07) | RF-11 |
| CU-10 | Ver solución modelo | Estudiante (extend de CU-07) | RF-12 |
| CU-11 | Consultar progreso y puntos | Estudiante | RF-13 |
| CU-12 | Ver ranking | Estudiante | RF-14 |
| CU-13 | Estudiar material | Estudiante | RF-15 |
| CU-14 | Publicar consulta en el foro | Estudiante | RF-16 |
| CU-15 | Responder consulta | Estudiante | RF-17 |
| CU-16 | Moderar foro | Administrador | RF-18 |
| CU-17 | Ver notificaciones | Estudiante | RF-19 |

### 4.3 Especificación detallada de los casos de uso principales

#### CU-02 — Iniciar sesión

- **Actores:** Estudiante, Administrador · **RF:** RF-02
- **Precondiciones:** el usuario tiene una cuenta activa.
- **Flujo principal:**
  1. El usuario abre la pantalla de inicio de sesión.
  2. Ingresa su correo y contraseña.
  3. El sistema valida las credenciales.
  4. El sistema inicia la sesión y muestra la pantalla de inicio según su rol.
- **Flujos alternativos:**
  - *3a. Credenciales incorrectas:* el sistema muestra un mensaje genérico y vuelve al paso 2.
  - *3b. Cuenta desactivada:* el sistema informa que debe contactar al administrador.
  - *2a. Olvidó su contraseña:* solicita el restablecimiento; el sistema envía un enlace al correo registrado.
  - *4a. Cerrar sesión:* el usuario elige "Cerrar sesión" y el sistema invalida la sesión.
- **Postcondiciones:** hay una sesión activa asociada al rol del usuario (o la sesión fue cerrada).

#### CU-05 — Gestionar ejercicios y casos de prueba

- **Actor:** Administrador · **RF:** RF-05
- **Precondiciones:** sesión iniciada como Administrador; existe al menos un tema.
- **Flujo principal:**
  1. El administrador elige "Nuevo ejercicio".
  2. El sistema muestra el formulario (título, enunciado, tema, dificultad, lenguaje, código inicial, solución modelo y pistas opcionales).
  3. El administrador completa los datos y agrega los casos de prueba (entrada, salida esperada y si el caso es visible u oculto).
  4. El sistema ejecuta la solución modelo contra los casos de prueba.
  5. El sistema publica el ejercicio en el catálogo.
- **Flujos alternativos:**
  - *4a. La solución modelo falla algún caso:* el sistema no permite publicar e indica qué caso falló.
  - *4b. Datos obligatorios faltantes o sin casos de prueba:* el sistema indica el error y vuelve al paso 3.
  - *1a. Editar o archivar un ejercicio:* el ejercicio archivado deja de mostrarse, pero se conservan los intentos y puntos ya registrados.
- **Postcondiciones:** el ejercicio queda disponible para los estudiantes.

#### CU-06 — Explorar ejercicios

- **Actor:** Estudiante · **RF:** RF-06
- **Precondiciones:** sesión iniciada como Estudiante.
- **Flujo principal:**
  1. El estudiante abre el catálogo de ejercicios.
  2. El sistema muestra los temas y sus ejercicios con dificultad, puntos posibles y el estado de cada uno para ese estudiante.
  3. El estudiante filtra por tema, dificultad o estado.
  4. El estudiante selecciona un ejercicio y se continúa con CU-07.
- **Flujos alternativos:**
  - *2a. No hay ejercicios publicados:* el sistema muestra un mensaje informativo.
  - *3a. Los filtros no devuelven resultados:* el sistema lo informa y ofrece limpiar los filtros.
- **Postcondiciones:** no se modifican datos.

#### CU-07 — Resolver ejercicio

- **Actor:** Estudiante · **RF:** RF-07
- **Precondiciones:** sesión iniciada; el ejercicio está publicado.
- **Flujo principal:**
  1. El estudiante abre un ejercicio.
  2. El sistema muestra el enunciado, la dificultad, los puntos posibles, los casos de ejemplo y el editor con el código inicial (o su último intento).
  3. El estudiante escribe su solución.
  4. El estudiante elige "Ejecutar y evaluar".
  5. El sistema evalúa la solución (CU-08, include).
  6. El sistema muestra el resultado de cada caso y los puntos obtenidos.
  7. Si aprobó todos los casos, el ejercicio pasa a estado "Resuelto".
- **Flujos alternativos:**
  - *6a. No aprobó todos los casos:* el sistema muestra los casos fallidos visibles y el estudiante puede volver al paso 3. No se acreditan puntos.
  - *3a. Pedir una pista:* se ejecuta CU-09 (extend).
  - *3b. Ver la solución modelo:* se ejecuta CU-10 (extend).
  - *2a. El ejercicio ya estaba resuelto:* el estudiante puede practicar de nuevo, pero no suma puntos.
- **Postcondiciones:** el intento queda registrado; si resolvió por primera vez, se acreditan los puntos y se actualiza su progreso.

#### CU-08 — Evaluar solución automáticamente

- **Actor:** Sistema (invocado por CU-07) · **RF:** RF-08, RF-09, RF-10
- **Precondiciones:** el estudiante envió código para un ejercicio con casos de prueba.
- **Flujo principal:**
  1. El sistema recibe el código del estudiante.
  2. Ejecuta cada caso de prueba en un entorno aislado, con límite de tiempo y de memoria.
  3. Compara la salida obtenida con la esperada.
  4. Registra el intento (código, fecha y resultado de cada caso).
  5. Calcula los puntos según el sistema de puntos.
  6. Acredita los puntos si corresponde.
  7. Devuelve el resultado a CU-07.
- **Flujos alternativos:**
  - *2a. Error de ejecución o tiempo o memoria excedidos:* el caso se marca como fallido con un mensaje explicativo.
  - *2b. El entorno de ejecución no está disponible:* el sistema informa el problema y el intento no se cuenta.
  - *6a. El ejercicio ya había sido resuelto:* no se acreditan puntos.
- **Postcondiciones:** el intento queda en el historial y los puntos del estudiante están actualizados.

#### CU-09 — Pedir pista

- **Actor:** Estudiante · **RF:** RF-11
- **Precondiciones:** el estudiante está resolviendo un ejercicio (CU-07) que tiene pistas sin usar.
- **Flujo principal:**
  1. El estudiante elige "Pedir pista".
  2. El sistema informa el costo en puntos y pide confirmación.
  3. El estudiante confirma.
  4. El sistema muestra la siguiente pista y registra su uso.
- **Flujos alternativos:**
  - *3a. El estudiante cancela:* no se muestra la pista ni se descuentan puntos.
  - *1a. El ejercicio no tiene más pistas:* la opción aparece deshabilitada.
- **Postcondiciones:** la pista queda registrada y su costo se aplica al puntaje del ejercicio.

#### CU-10 — Ver solución modelo

- **Actor:** Estudiante · **RF:** RF-12
- **Precondiciones:** el estudiante está en un ejercicio (CU-07).
- **Flujo principal:**
  1. El estudiante elige "Ver solución".
  2. Si el ejercicio no está resuelto, el sistema advierte que no otorgará puntos y pide confirmación.
  3. El estudiante confirma.
  4. El sistema muestra la solución modelo.
- **Flujos alternativos:**
  - *3a. El estudiante cancela:* el ejercicio sigue igual.
  - *2a. El ejercicio ya estaba resuelto:* la solución se muestra sin advertencia.
- **Postcondiciones:** si el ejercicio no estaba resuelto, queda marcado como "visto con solución" y no otorga puntos.

#### CU-11 — Consultar progreso y puntos

- **Actor:** Estudiante · **RF:** RF-13
- **Precondiciones:** sesión iniciada como Estudiante.
- **Flujo principal:**
  1. El estudiante abre "Mi progreso".
  2. El sistema muestra sus puntos totales, su nivel, el avance por tema (ejercicios resueltos sobre el total) y los últimos intentos con los puntos ganados.
  3. El estudiante selecciona un tema.
  4. El sistema muestra los ejercicios pendientes y los que tuvieron intentos fallidos.
- **Flujos alternativos:**
  - *2a. El estudiante aún no tiene actividad:* el sistema lo invita a resolver su primer ejercicio (CU-06).
- **Postcondiciones:** no se modifican datos.

#### CU-14 — Publicar consulta en el foro

- **Actor:** Estudiante · **RF:** RF-16
- **Precondiciones:** sesión iniciada como Estudiante.
- **Flujo principal:**
  1. El estudiante abre el foro de un ejercicio o tema y elige "Nueva consulta".
  2. Completa título, descripción y, opcionalmente, un fragmento de código.
  3. El sistema valida los datos.
  4. El sistema publica la consulta.
- **Flujos alternativos:**
  - *3a. Campos obligatorios vacíos:* el sistema indica los faltantes y vuelve al paso 2.
  - *2a. Hay consultas similares:* el sistema sugiere hilos existentes antes de publicar; el estudiante puede continuar igualmente.
- **Postcondiciones:** la consulta queda abierta y visible en el foro.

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