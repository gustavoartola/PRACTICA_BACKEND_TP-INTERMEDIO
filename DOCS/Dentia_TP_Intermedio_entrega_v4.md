## Trabajo Práctico Final — Entrega intermedia

**Curso:** Backend Developer · UTN Buenos Aires  
**Módulo:** Bases de Datos No Relacionales  
**Alumno:** Gustavo Artola  
**Base de datos:** MongoDB

---

## 1. Elección del dominio 
Dentia es una aplicación web de gestión odontológica que permite a los pacientes solicitar turnos y realizar consultas, y a los profesionales, asistentes y administradores gestionar la atención del consultorio según sus roles.

Además, el modelo incluye colecciones para administrar el contenido del portal.

## 2. Diagrama del modelo

El modelo de datos de Dentia se organiza en colecciones de MongoDB. Las relaciones entre documentos se implementan mediante referencias `ObjectId`; cuando un documento puede referenciar múltiples elementos de una colección, se utilizan arrays de referencias.

El diagrama presenta las colecciones con sus campos principales, tipos de datos y relaciones.

**Diagrama actualizado — 08/12/2026**

![Modelo de datos de Dentia actualizado al 08/12/2026](images/dentia_08_12_2026.png)

### 2.1. Relaciones entre colecciones

**Relación principal seleccionada:** Turnos–Pacientes (N:1).
La entidad principal es `turnos` y la entidad referenciada es `pacientes`. Cada turno corresponde a un único paciente, mientras que un paciente
puede tener cero o múltiples turnos. La relación se implementa mediante el campo `turnos.paciente`, de tipo ObjectId, que referencia a `pacientes._id`.

| Colecciones | Relación | Descripción |
|---|---|---|
| Pacientes–Personas | 1:1 | Cada paciente referencia exactamente una persona mediante `pacientes.persona`. Una persona puede tener cero o un perfil de paciente. |
| Profesionales–Personas | 1:1 | Cada profesional referencia exactamente una persona mediante `profesionales.persona`. Una persona puede tener cero o un perfil profesional. |
| Usuarios–Personas | 1:1 | Cada usuario referencia exactamente una persona mediante `usuarios.persona`. Una persona puede tener cero o una cuenta de usuario. |
| Usuarios–Roles | N:M | Un usuario puede tener uno o varios roles, y un rol puede estar asignado a múltiples usuarios. Se implementa mediante el array `usuarios.roles`. |
| Profesionales–Especialidades | N:M | Un profesional puede tener varias especialidades, y una especialidad puede estar asociada a varios profesionales. Se implementa mediante el array `profesionales.especialidades`. |
| Pacientes–Planes | N:1 | Cada paciente puede referenciar un plan mediante `pacientes.cobertura.plan` o no tener cobertura. Un plan puede estar asociado a múltiples pacientes. |
| Planes–Obras sociales | N:1 | Cada plan referencia una única obra social mediante `planes.obra_social`. Una obra social puede tener varios planes. |
| Agendas–Profesionales | N:1 | Cada bloque de disponibilidad referencia a un único profesional mediante `agendas.profesional`. Un profesional puede tener varios bloques de disponibilidad. |
| Turnos–Profesionales | N:1 | Cada turno referencia a un único profesional mediante `turnos.profesional`. Un profesional puede tener múltiples turnos. |
| Turnos–Especialidades | N:1 | Cada turno referencia a una única especialidad mediante `turnos.especialidad`. Una especialidad puede estar asociada a múltiples turnos. |
| Turnos–Pacientes | N:1 | Cada turno referencia a un único paciente mediante `turnos.paciente`. Un paciente puede tener cero o múltiples turnos. |
| Historias clínicas–Turnos | 1:1 | Cada registro de atención clínica referencia a un único turno mediante `historias_clinicas.turno`. Un turno puede generar cero o un registro de atención clínica. |
| Historias clínicas–Pacientes | N:1 | Cada registro de atención referencia a un único paciente mediante `historias_clinicas.paciente`. Un paciente puede tener múltiples registros de atención. |
| Historias clínicas–Profesionales | N:1 | Cada registro de atención referencia a un único profesional mediante `historias_clinicas.profesional`. Un profesional puede realizar múltiples atenciones. |
| Historias clínicas–Consultorios | N:1 | Cada registro de atención referencia a un único consultorio mediante `historias_clinicas.consultorio`. En un consultorio pueden realizarse múltiples atenciones. |
| Consultas–Usuarios | N:1 | Cada consulta puede referenciar a un usuario mediante `consultas.usuario` o no tener usuario asociado si se realiza sin iniciar sesión. Un usuario puede realizar cero o múltiples consultas. |


NOTA: Las relaciones se presentan indicando en primer lugar la colección que contiene el campo de referencia y, en segundo lugar, la colección
referenciada. La cardinalidad se expresa siguiendo ese mismo orden.

### 2.2. Decisiones de diseño

**Centralización de personas.** La colección `personas` concentra los datos personales. Una misma persona puede tener perfiles de paciente y profesional sin duplicar esos datos, y puede disponer de una única cuenta de usuario con los roles correspondientes. La existencia de un perfil de paciente o profesional no exige que la persona tenga una cuenta de acceso.

**Registro de atenciones clínicas.** Cada documento de `historias_clinicas` representa una atención realizada. Se mantienen las referencias al paciente y al profesional tanto en `turnos` como en `historias_clinicas` para permitir consultas directas sobre ambas colecciones.

Al registrar la atención, el sistema genera el documento clínico utilizando las referencias del turno asociado. Esta decisión introduce una redundancia controlada que simplifica la consulta de antecedentes por paciente o profesional. La aplicación será responsable de mantener la consistencia entre ambos documentos.



## 3. Justificación de embeber vs. referenciar

En el modelo de Dentia se utilizan referencias y datos embebidos según la relación entre los datos, su reutilización y la forma en que se consultarán y actualizarán.

### 3.1. Datos referenciados

**Turnos-Pacientes (N:1):** 

- Entidad principal= Turnos.
- Entidad Referenciada: Pacientes.

Se utiliza una referencia desde la colección `turnos` hacia la colección `pacientes`, mediante el campo `paciente` de tipo ObjectId.

Se decide no embeber los datos del paciente dentro de cada turno, ya que un mismo paciente puede tener múltiples turnos a lo largo del tiempo. Embeber sus datos generaría redundancia y posibles inconsistencias ante modificaciones posteriores.

La referencia permite mantener una única fuente de información del paciente y recuperar sus datos cuando sea necesario.


**Historias clínicas.** Los registros de atención se almacenan en una colección independiente porque un paciente puede acumular múltiples atenciones y estas deben poder consultarse por paciente, profesional o turno. Cada documento referencia al turno correspondiente. También conserva las referencias al paciente y al profesional para facilitar consultas directas; la aplicación será responsable de mantener su consistencia con el turno asociado.

### 3.2. Datos embebidos

**Cobertura en pacientes.** Se embeben los datos de cobertura asociados al paciente (una cobertura por paciente), como su número de afiliado, porque forman parte de su perfil y habitualmente se consultan junto con él. El plan se mantiene como referencia a planes, ya que un mismo plan puede ser compartido por múltiples pacientes. De esta manera, se separan los datos particulares de la afiliación de los datos reutilizables del plan.

**Redes en profesionales.** Se embeben los enlaces a las redes sociales porque son atributos del perfil profesional, se muestran junto con sus demás datos y no requieren una colección independiente.

**Imágenes en home.** Se mantiene la información de las imágenes dentro del documento de home porque forma parte del contenido de esa sección y se consulta para presentarla.

**Características y experiencia en sobre_mi.** Se embeben porque son contenidos descriptivos propios de esa sección y se presentan junto con ella. Mantenerlos dentro del mismo documento agrupa la información necesaria para mostrar la sección sin introducir referencias adicionales.


## 4. Índices propuestos

Se proponen los siguientes índices para evitar registros duplicados, respaldar las cardinalidades del modelo y optimizar las consultas habituales de Dentia.

### 4.1. Índices únicos

| Colección | Campo | Finalidad |
|---|---|---|
| `personas` | `dni` | Evitar registrar dos personas con el mismo DNI, almacenado en un formato uniforme. |
| `pacientes` | `persona` | Garantizar que una persona tenga como máximo un perfil de paciente. |
| `profesionales` | `persona` | Garantizar que una persona tenga como máximo un perfil profesional. |
| `profesionales` | `matricula` | Evitar registrar dos profesionales con la misma matrícula. |
| `usuarios` | `persona` | Garantizar que una persona tenga como máximo una cuenta de usuario. |
| `usuarios` | `email` | Evitar cuentas con el mismo email de acceso. |
| `roles` | `nombre` | Evitar roles duplicados por nombre. |
| `especialidades` | `nombre` | Evitar especialidades duplicadas por nombre. |
| `obras_sociales` | `nombre` | Evitar obras sociales duplicadas por nombre. |
| `historias_clinicas` | `turno` | Garantizar que un turno tenga como máximo un registro de atención clínica. |
| `turnos` | `paciente` | Optimiza la búsqueda de turnos por paciente. |
| `turnos` | `profesional`, `fecha_hora` | Compuesto único | Optimiza las búsquedas por profesional y fecha, evitando la asignación de turnos con el mismo horario de inicio para un mismo profesional. |

```javascript
// 1. Personas: DNI único
db.personas.createIndex({ dni: 1 }, { unique: true })

// 2. Pacientes: un perfil de paciente por persona
db.pacientes.createIndex({ persona: 1 }, { unique: true })

// 3. Profesionales: un perfil profesional por persona
db.profesionales.createIndex({ persona: 1 }, { unique: true })

// 4. Profesionales: matrícula única
db.profesionales.createIndex({ matricula: 1 }, { unique: true })

// 5. Usuarios: una cuenta por persona
db.usuarios.createIndex({ persona: 1 }, { unique: true })

// 6. Usuarios: email de acceso único
db.usuarios.createIndex({ email: 1 }, { unique: true })

// 7. Roles: nombre único
db.roles.createIndex({ nombre: 1 }, { unique: true })

// 8. Especialidades: nombre único
db.especialidades.createIndex({ nombre: 1 }, { unique: true })

// 9. Obras sociales: nombre único
db.obras_sociales.createIndex({ nombre: 1 }, { unique: true })

// 10. Historias clínicas: como máximo una atención por turno
db.historias_clinicas.createIndex({ turno: 1 }, { unique: true })

// 11. Turnos: optimiza la búsqueda de turnos por paciente
db.turnos.createIndex({ paciente: 1 })

// 12. Turnos: Evita la asignación de múltiples turnos a un mismo profesional para la misma fecha_hora.
db.turnos.createIndex({ profesional: 1, fecha_hora: 1},{unique: true})

```

### 4.2. Índices para consultas

| Colección | Campo o campos | Finalidad |
|---|---|---|
| `turnos` | `paciente` | Acelerar la búsqueda de todos los turnos asociados a un paciente, correspondiente a la relación principal 1:N. |
| `turnos` | `profesional`, `fecha` | Agilizar la consulta de los turnos de un profesional para una fecha determinada. |
| `agendas` | `profesional`, `dia` | Agilizar la búsqueda de los bloques de disponibilidad de un profesional en un día de la semana. |
| `historias_clinicas` | `paciente`, `fecha_atencion` | Facilitar la consulta cronológica de las atenciones de un paciente. |

```javascript
// 11. Buscar los turnos de un paciente
db.turnos.createIndex({ paciente: 1 })

// 12. Buscar los turnos de un profesional por fecha
db.turnos.createIndex({ profesional: 1, fecha: 1 })

// 13. Consultar la disponibilidad de un profesional por día
db.agendas.createIndex({ profesional: 1, dia: 1 })

// 14. Consultar las atenciones de un paciente, de más reciente a más antigua
db.historias_clinicas.createIndex({ paciente: 1, fecha_atencion: -1 })
```


## 5. Documentos de ejemplo

Se adjuntan exportaciones de MongoDB Compass en JSON extendido. Los valores `ObjectId` se representan con `$oid` y las fechas BSON con `$date`.

| Colección | Archivo JSON | Cantidad |
|---|---|---:|
| `agendas` | dentia.agendas.json | 10 |
| `consultas` | dentia.consultas.json | 5 |
| `consultorios` | dentia.consultorios.json | 1 |
| `especialidades` | dentia.especialidades.json | 5 |
| `galerias` | dentia.galerias.json | 5 |
| `historias_clinicas` | dentia.historias_clinicas.json | 3 |
| `home` | dentia.home.json | 1 |
| `obras_sociales` | dentia.obras_sociales.json | 5 |
| `pacientes` | dentia.pacientes.json | 5 |
| `personas` | dentia.personas.json | 10 |
| `planes` | dentia.planes.json | 5 |
| `profesionales` | dentia.profesionales.json | 3 |
| `roles` | dentia.roles.json | 4 |
| `sobre_mi` | dentia.sobre_mi.json | 1 |
| `tratamientos` | dentia.tratamientos.json | 5 |
| `turnos` | dentia.turnos.json | 3 |
| `usuarios` | dentia.usuarios.json | 5 |
| **Total** | **17 colecciones** | **76** |


### Justificación de excepciones en la cantidad de documentos

Si bien la consigna establece la incorporación de entre 3 y 5 documentos por colección, se contemplan determinadas excepciones fundamentadas en las características funcionales del sistema y la integridad referencial del modelo.

- **personas (10 documentos):** centraliza los datos de identidad de pacientes, profesionales y usuarios. La cantidad de documentos responde a las necesidades de las entidades relacionadas.

- **home (1 documento):** almacena el contenido de la página principal del sitio web. Debido a su naturaleza, se utiliza un único documento para representar la configuración de esta sección.

- **sobre_mi (1 documento):** almacena el contenido institucional de la sección de presentación profesional del sitio web. Al tratarse de una sección única, no requiere múltiples documentos.

- **consultorios (1 documento):** el escenario funcional representado contempla actualmente un único establecimiento odontológico. No obstante, el modelo permite incorporar múltiples consultorios sin necesidad de modificar su estructura.

- **agendas (10 documentos):** representa la disponibilidad semanal de un profesional, distribuida de lunes a viernes en dos franjas horarias diarias. La cantidad de documentos permite representar una agenda semanal completa y funcional.

Para las restantes colecciones se procura respetar el rango de 3 a 5 documentos solicitado en la consigna.


### Nota sobre las contraseñas de prueba

Para esta entrega intermedia, centrada en el diseño y la justificación del esquema de datos, los documentos de ejemplo de `usuarios` contienen contraseñas ficticias en texto plano, únicamente para ilustrar el campo `password`. No son credenciales reales ni se utilizarán en un entorno operativo. En la implementación del backend, las contraseñas se almacenarán mediante un hash de contraseña seguro con salt, nunca en texto plano. Los datos personales y de acceso publicados en el repositorio deberán ser exclusivamente de prueba.
