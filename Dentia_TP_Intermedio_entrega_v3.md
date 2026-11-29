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

**Diagrama — parte 1**

![Modelo de datos de Dentia, parte 1](dentia_data_modeling_28_11_2026_parte1.png)

**Diagrama — parte 2**

![Modelo de datos de Dentia, parte 2](dentia_data_modeling_28_11_2026_parte%202.png)

### 2.1. Relaciones entre colecciones

**Relación principal seleccionada:** Pacientes–Turnos (1:N). La entidad principal es pacientes y la entidad referenciada es turnos. Un paciente puede tener cero o múltiples turnos, mientras que cada turno corresponde a un único paciente. La relación se implementa mediante el campo turnos.paciente, de tipo ObjectId, que referencia a pacientes._id.

| Colecciones | Relación | Descripción |
|---|---|---|
| Pacientes–Personas | 1:1 | Cada paciente referencia exactamente una persona mediante `pacientes.persona`. Una persona puede tener cero o un perfil de paciente. |
| Profesionales–Personas | 1:1 | Cada profesional referencia exactamente una persona mediante `profesionales.persona`. Una persona puede tener cero o un perfil profesional. |
| Personas–Usuarios | 1:1 | Una persona puede tener cero o una cuenta de usuario. Cada usuario pertenece a exactamente una persona mediante `usuarios.persona`. |
| Usuarios–Roles | N:M | Un usuario puede tener uno o varios roles, y un rol puede estar asignado a múltiples usuarios. Se implementa mediante el array `usuarios.roles`. |
| Profesionales–Especialidades | N:M | Un profesional puede tener varias especialidades, y una especialidad puede estar asociada a varios profesionales. Se implementa mediante el array `profesionales.especialidades`. |
| Planes–Pacientes | 1:N | Un plan puede estar asociado a varios pacientes mediante `pacientes.cobertura.plan`; un paciente puede no tener cobertura. |
| Obras sociales–Planes | 1:N | Una obra social puede tener varios planes. Cada plan pertenece a una única obra social mediante `planes.obra_social`. |
| Profesionales–Agendas | 1:N | Un profesional puede tener varios bloques de disponibilidad. Cada bloque referencia a un único profesional mediante `agendas.profesional`. |
| Profesionales–Turnos | 1:N | Un profesional puede tener múltiples turnos. Cada turno referencia a un único profesional. |
| Especialidades–Turnos | 1:N | Una especialidad puede estar asociada a múltiples turnos. Cada turno referencia a una única especialidad. |
| Pacientes–Turnos | 1:N | Un paciente puede tener múltiples turnos. Cada turno referencia a un único paciente. |
| Turnos–Historias clínicas | 1:1 | Un turno puede generar cero o un registro de atención clínica. Cada registro corresponde a un único turno mediante `historias_clinicas.turno`. |
| Pacientes–Historias clínicas | 1:N | Un paciente puede tener múltiples registros de atención. Cada registro corresponde a un único paciente. |
| Profesionales–Historias clínicas | 1:N | Un profesional puede realizar múltiples atenciones. Cada registro corresponde a un único profesional. |
| Consultorios–Historias clínicas | 1:N | En un consultorio pueden realizarse múltiples atenciones. Cada registro identifica un único consultorio. |
| Usuarios–Consultas | 1:N | Un usuario puede realizar cero o múltiples consultas. Una consulta puede referenciar a un usuario mediante `consultas.usuario` o no tener usuario asociado si se realiza sin iniciar sesión. |

### 2.2. Decisiones de diseño

**Centralización de personas.** La colección `personas` concentra los datos personales. Una misma persona puede tener perfiles de paciente y profesional sin duplicar esos datos, y puede disponer de una única cuenta de usuario con los roles correspondientes. La existencia de un perfil de paciente o profesional no exige que la persona tenga una cuenta de acceso.

**Registro de atenciones clínicas.** Cada documento de `historias_clinicas` representa una atención realizada. Se mantienen las referencias al paciente y al profesional tanto en `turnos` como en `historias_clinicas` para permitir consultas directas sobre ambas colecciones.

Al registrar la atención, el sistema genera el documento clínico utilizando las referencias del turno asociado. Esta decisión introduce una redundancia controlada que simplifica la consulta de antecedentes por paciente o profesional. La aplicación será responsable de mantener la consistencia entre ambos documentos.



## 3. Justificación de embeber vs. referenciar

En el modelo de Dentia se utilizan referencias y datos embebidos según la relación entre los datos, su reutilización y la forma en que se consultarán y actualizarán.

### 3.1. Datos referenciados

**Pacientes–Turnos (1:N): entidad principal y entidad referenciada.** Se decidió almacenar los turnos en una colección independiente, en lugar de embeberlos en cada paciente, porque un paciente puede acumular múltiples turnos a lo largo del tiempo. Además, los turnos se crean, consultan y actualizan según su fecha, profesional, especialidad y estado. Mantenerlos en una colección separada permite consultar la agenda de turnos de distintos pacientes sin tener que recorrer los documentos de cada paciente. La relación se establece mediante turnos.paciente, que referencia a pacientes._id.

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
| `agendas` | [Ver JSON](dentia.agendas.json) | 10 |
| `especialidades` | [Ver JSON](dentia.especialidades.json) | 5 |
| `galerias` | [Ver JSON](dentia.galerias.json) | 8 |
| `historias_clinicas` | [Ver JSON](dentia.historias_clinicas.json) | 3 |
| `obras_sociales` | [Ver JSON](dentia.obras_sociales.json) | 6 |
| `pacientes` | [Ver JSON](dentia.pacientes.json) | 5 |
| `personas` | [Ver JSON](dentia.personas.json) | 10 |
| `planes` | [Ver JSON](dentia.planes.json) | 12 |
| `profesionales` | [Ver JSON](dentia.profesionales.json) | 3 |
| `roles` | [Ver JSON](dentia.roles%281%29.json) | 4 |
| `sobre_mi` | [Ver JSON](dentia.sobre_mi%281%29.json) | 1 |
| `tratamientos` | [Ver JSON](dentia.tratamientos.json) | 5 |
| `turnos` | [Ver JSON](dentia.turnos%282%29.json) | 3 |
| `usuarios` | [Ver JSON](dentia.usuarios.json) | 10 |

### Nota sobre las contraseñas de prueba

Para esta entrega intermedia, centrada en el diseño y la justificación del esquema de datos, los documentos de ejemplo de `usuarios` contienen contraseñas ficticias en texto plano, únicamente para ilustrar el campo `password`. No son credenciales reales ni se utilizarán en un entorno operativo. En la implementación del backend, las contraseñas se almacenarán mediante un hash de contraseña seguro con salt, nunca en texto plano. Los datos personales y de acceso publicados en el repositorio deberán ser exclusivamente de prueba.

### Control de la entrega

La consigna solicita de 3 a 5 documentos por colección. Se mantienen las exportaciones originales sin recortarlas ni inventar datos:

- Faltan ejemplos de `consultas`, `consultorios` y `home`.
- `sobre_mi` tiene 1 documento. `pacientes` (5) y `profesionales` (3) ya cumplen el rango solicitado.
- `agendas` (10), `galerias` (8), `obras_sociales` (6), `personas` (10), `planes` (12) y `usuarios` (10) superan el rango solicitado.
- Las referencias a `consultorios` de las historias clínicas no pueden verificarse contra un JSON de esa colección hasta incorporarlo. Al seleccionar ejemplos, deben conservarse los documentos referenciados.

---
*Dentia · Diseño de base de datos MongoDB · Entrega intermedia*
