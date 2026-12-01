# Modelo entidad–relación

Proyecto: archivo histórico y genealógico de San Andrés de la Cal, Tepoztlán, Morelos, México.

Actualizado: 2026-12-01.

## 1. Alcance del diseño

Este documento describe el diseño vigente para admitir varios árboles y colaboradores. Al actualizarlo se sustituyen las decisiones que cambien, sin conservar un historial ni comparaciones con diseños anteriores.

`Gardener` es el nombre acordado para la participación de un usuario en un árbol. `Tree.visibility` determina si el árbol es `public` o `private`; `Tree.status`, si está `active` o `archived`. `Tree.picture` identifica visualmente el árbol en los listados. `Tree.description` presenta el árbol en los listados y `Tree.documentation` contiene su documentación extensa. `Tree.updated_at` registra la última modificación del árbol o de su contenido. `Person.place_of_birth` y `Person.place_of_death` identifican los lugares de nacimiento y fallecimiento mediante `Place`. `Person.portrait` y `Person.tree_portrait` contienen los retratos para resultados de búsqueda y nodos del árbol. `PersonPicture` contiene las imágenes de la galería; `PersonAudio`, `PersonVideo` y `PersonDocument` contienen los audios, videos y documentos de la persona. Los demás nombres en inglés siguen sujetos a revisión.

`PersonBiography` contiene las biografías y autobiografías de una persona. `Biographer` permite compartir los datos de un autor entre varias biografías del mismo árbol; `PersonBiography.is_autobiography` identifica explícitamente los textos autobiográficos.

`Tree`, `Person`, `Biographer` y `Place` incluyen `created_by`, `created_at`, `updated_by` y `updated_at`. Las biografías, imágenes, audios, videos y documentos conservan sus fechas de creación y modificación; sus responsables se consultan en `TreeActivity`. En `Person` y `Tree`, la última actualización incluye también sus contenidos relacionados.

`Place` identifica lugares de cualquier país mediante un nombre, una descripción y coordenadas opcionales. Cada registro pertenece a un árbol y conserva los jardineros responsables de su creación y última modificación.

`TreeActivity` registra las acciones realizadas sobre el árbol, sus personas, sus jardineros, sus autores de biografías y sus lugares, con el jardinero responsable, el objetivo y los valores que cambiaron.

Los detalles técnicos propuestos y las decisiones pendientes se indican expresamente. [models.py](models.py) sirve como referencia de implementación; este documento define el diseño y no implica que todos sus campos estén implementados.

| Modelo | Propósito | Definición |
| --- | --- | --- |
| `User` — Usuario | Cuenta de quien accede al sitio y participa en árboles. | Esquema de autenticación propuesto. |
| `Tree` — Árbol | Colección de personas, relaciones e historias, con imagen representativa, presentación, documentación, visibilidad y estado. | Entidad, imagen representativa, descripción breve, documentación extensa, actualización del contenido, visibilidad y estado acordados; detalles técnicos propuestos. |
| `Gardener` | Participación de un usuario en un árbol y su rol. | Nombre, relación y roles acordados; detalles técnicos propuestos. |
| `TreeActivity` | Bitácora de acciones realizadas dentro de un árbol. | Nombre, campos y reglas acordados; conservación al eliminar el árbol completo pendiente de definir. |
| `Person` — Persona | Individuo documentado dentro de un árbol. | Pertenece a un solo árbol; tiene vínculos familiares con personas de ese árbol. |
| `PersonBiography` | Biografía o autobiografía de una persona. | Nombre, campos y relaciones acordados; orden de presentación y detalles técnicos propuestos. |
| `Biographer` | Autor compartido por biografías de un mismo árbol. | Nombre, campos y pertenencia al árbol acordados; reglas de eliminación pendientes de definir. |
| `PersonPicture` | Imagen de la galería de una persona. | Nombre, campos y orden de presentación acordados; detalles técnicos propuestos. |
| `PersonAudio` | Grabación de audio relacionada con una persona. | Nombre, campos y orden de presentación acordados; límites pendientes de definir. |
| `PersonVideo` | Video relacionado con una persona. | Nombre, campos y orden de presentación acordados; límites pendientes de definir. |
| `PersonDocument` | Documento relacionado con una persona. | Nombre, campos y orden de presentación acordados; límites pendientes de definir. |
| `Place` — Lugar | Lugar identificado por su nombre, descripción y coordenadas opcionales. | Nombre, diez campos y pertenencia al árbol acordados; tamaños de texto, precisión numérica y borrado de su FK a `Tree` pendientes de concretar. |

Una cuenta `User` y una ficha `Person` representan conceptos diferentes. Registrar a un antepasado no requiere crearle una cuenta, y no se presupone una vinculación automática entre ambos modelos.

## 2. Convenciones de campos

- **PK:** clave primaria del registro.
- **FK:** clave foránea hacia otro registro. Un atributo Django como `father` se almacena normalmente en una columna `father_id`.
- **M2M:** relación de muchos a muchos, implementada mediante una tabla intermedia.
- **Obligatorio:** requerido por la validación del modelo o formulario. No equivale a una restricción SQL que rechace cadenas vacías.
- **Opcional:** puede omitirse. Los textos opcionales usan `blank=True` y admiten una cadena vacía; las fechas, coordenadas y FK opcionales también usan `null=True`.
- **Automático:** el sistema asigna el valor; el editor no tiene que capturarlo.

Las tablas indican el tipo Django y su representación prevista en PostgreSQL. `ImageField` y `FileField` guardan referencias a archivos; con el almacenamiento previsto, los objetos estarán en R2. Los bytes de las imágenes, audios, videos y documentos no se guardan en las filas.

Se propone usar UUID como PK. Los tamaños de texto propuestos no son decisiones definitivas.

### Atribución editorial

`Tree`, `Person`, `Biographer` y `Place` incluyen `created_by`, `created_at`, `updated_by` y `updated_at`. `PersonBiography`, `PersonPicture`, `PersonAudio`, `PersonVideo` y `PersonDocument` conservan `created_at` y `updated_at`; sus responsables de creación y edición se registran en `TreeActivity`.

- En las cuatro entidades con atribución directa, `created_by` y `updated_by` son FK a `Gardener`, asignadas por la aplicación mediante la sesión autenticada. El jardinero debe pertenecer al árbol del registro y tener permiso para realizar la acción.
- Al completar la creación de esas entidades, ambas FK apuntan al jardinero que las incorporó y se inicializan sus fechas. La creación de `Tree` asigna esas FK después de registrar a su jardinero propietario, dentro de la misma transacción.
- `created_by` y `created_at` conservan su asignación durante las ediciones. `updated_by` y `updated_at` cambian juntos únicamente ante modificaciones reales; los guardados sin cambios conservan ambos valores.
- En las biografías y archivos, `created_at` registra su incorporación al sitio y `updated_at` su última modificación real. La bitácora identifica al jardinero responsable y al elemento afectado mediante su tipo y UUID.
- Las modificaciones de los contenidos de una persona actualizan también `Person.updated_by` y `Person.updated_at`, junto con las fechas del contenido cuando corresponda. La autoría del texto se identifica mediante `Biographer`.
- `Tree.updated_by` acompaña a `Tree.updated_at`: refleja la última modificación del árbol, sus contenidos o sus participaciones. Actualizar esos resúmenes forma parte de la acción original.
- Editar un `Biographer` o `Place` actualiza su propia atribución y la del árbol. Las personas que los referencian conservan sus propios responsables y fechas; las biografías conservan sus fechas.
- Las FK de atribución admiten `NULL` y utilizan `SET_NULL` al eliminar la participación del jardinero; los registros y sus actividades se conservan. `TreeActivity.gardener_name` mantiene el nombre histórico del responsable de cada acción.
- El cambio, las fechas y los campos de atribución que correspondan, `Tree.updated_by`, `Tree.updated_at` y su actividad se guardan en la misma transacción. El mantenimiento de estos campos no genera actividades adicionales.

## 3. Diagrama del núcleo

Todas las relaciones entre `Tree` y `User` se representan mediante `Gardener`. La propiedad del árbol corresponde al rol `owner`.

```mermaid
erDiagram
    User ||--o{ Gardener : participa
    Tree ||--|{ Gardener : tiene
    Tree ||--o{ Person : contiene
    Tree ||--o{ Biographer : contiene
    Tree ||--o{ Place : contiene
    Tree ||--o{ TreeActivity : registra
    TreeActivity }o--o| Gardener : gardener
    Tree }o--o| Gardener : created_by
    Tree }o--o| Gardener : updated_by
    Biographer }o--o| Gardener : created_by
    Biographer }o--o| Gardener : updated_by
    Person }o--o| Gardener : created_by
    Person }o--o| Gardener : updated_by
    Place }o--o| Gardener : created_by
    Place }o--o| Gardener : updated_by
    Person ||--o{ PersonBiography : tiene
    PersonBiography }o--o| Biographer : biographer
    Person ||--o{ PersonPicture : tiene
    Person ||--o{ PersonAudio : tiene
    Person ||--o{ PersonVideo : tiene
    Person ||--o{ PersonDocument : tiene
    Person }o--o| Place : place_of_birth
    Person }o--o| Place : place_of_death
    Person }o--o| Person : father
    Person }o--o| Person : mother
```

| Relación | Cardinalidad y significado |
| --- | --- |
| `User` ↔ `Tree` | Muchos a muchos mediante `Gardener`. Un usuario puede participar en varios árboles con roles diferentes. |
| `Tree` → `Gardener` | Un árbol válido tiene al menos un participante con rol `owner`; puede tener más participantes. Esa condición requiere validación adicional a las FK. |
| `Tree` → `Person` | Un árbol contiene cero o muchas personas. Cada persona pertenece a un solo árbol. |
| `Tree` → `Biographer` | Un árbol contiene cero o muchos autores de biografías. Cada registro de autor pertenece a un solo árbol. |
| `Tree` → `Place` | Un árbol contiene cero o muchos lugares. Cada registro de lugar pertenece a un solo árbol. |
| `Tree` → `TreeActivity` | Un árbol tiene cero o muchas actividades. Cada actividad pertenece a un solo árbol. |
| `TreeActivity` → `Gardener`, por `gardener` | Cada actividad tiene un jardinero al registrarse; la referencia puede quedar vacía si después se elimina su participación. Un jardinero puede realizar muchas actividades. |
| `Tree` → `Gardener`, por `created_by` | Cada registro identifica al jardinero que lo creó; la referencia puede quedar vacía al retirar su participación. Un jardinero puede crear muchos registros. |
| `Tree` → `Gardener`, por `updated_by` | Identifica al último jardinero que modificó el árbol, su contenido o sus participaciones; la referencia puede quedar vacía al retirar su participación. Un jardinero puede figurar en muchos registros. |
| `Biographer` → `Gardener`, por `created_by` | Cada registro identifica al jardinero que lo registró; la referencia puede quedar vacía al retirar su participación. Un jardinero puede crear muchos registros. |
| `Biographer` → `Gardener`, por `updated_by` | Identifica al último jardinero que modificó sus datos; la referencia puede quedar vacía al retirar su participación. Un jardinero puede figurar en muchos registros. |
| `Person` → `Gardener`, por `created_by` | Cada persona tiene un jardinero creador al registrarse; la referencia puede quedar vacía si después se elimina su participación. Un jardinero puede crear muchas fichas. |
| `Person` → `Gardener`, por `updated_by` | Cada persona identifica al último jardinero que modificó su ficha o contenidos; la referencia puede quedar vacía si después se elimina su participación. Un jardinero puede figurar en muchas fichas. |
| `Place` → `Gardener`, por `created_by` | Cada lugar identifica al jardinero que lo registró; la referencia puede quedar vacía si después se elimina su participación. Un jardinero puede crear muchos lugares. |
| `Place` → `Gardener`, por `updated_by` | Cada lugar identifica al último jardinero que lo modificó; la referencia puede quedar vacía si después se elimina su participación. Un jardinero puede figurar en muchos lugares. |
| `Person` → `PersonBiography` | Una persona tiene cero o muchas biografías. Cada biografía trata sobre una sola persona. |
| `PersonBiography` → `Biographer`, por `biographer` | Cada biografía tiene cero o un autor registrado. Un autor puede estar relacionado con cero o muchas biografías del mismo árbol. |
| `Person` → `PersonPicture` | Una persona tiene cero o muchas imágenes de galería. Cada imagen pertenece a una sola persona. |
| `Person` → `PersonAudio` | Una persona tiene cero o muchos audios. Cada audio pertenece a una sola persona; la cantidad máxima queda pendiente de definir. |
| `Person` → `PersonVideo` | Una persona tiene cero o muchos videos. Cada video pertenece a una sola persona; la cantidad máxima queda pendiente de definir. |
| `Person` → `PersonDocument` | Una persona tiene cero o muchos documentos. Cada documento pertenece a una sola persona; la cantidad máxima queda pendiente de definir. |
| `Person` → `Person`, por `father` | Una persona tiene cero o un padre registrado; ese padre puede tener muchos hijos. |
| `Person` → `Person`, por `mother` | Una persona tiene cero o una madre registrada; esa madre puede tener muchos hijos. |
| `Person` → `Place`, por `place_of_birth` | Una persona tiene cero o un lugar de nacimiento registrado; un lugar puede ser utilizado por muchas personas del mismo árbol. |
| `Person` → `Place`, por `place_of_death` | Una persona tiene cero o un lugar de fallecimiento registrado; un lugar puede ser utilizado por muchas personas del mismo árbol. |

La genealogía se registra mediante `Person.father` y `Person.mother`. Las personas con hijos en común se identifican consultando esas filiaciones dentro del mismo árbol; de ahí se obtienen las agrupaciones mostradas en la visualización.

El objetivo de una actividad se identifica mediante `target_type` y `target_id`, sin FK al registro afectado. Las relaciones de la bitácora dibujadas corresponden a sus FK `tree` y `gardener`.

## 4. User — Usuario

**Propuesta técnica:** usuario propio de Django derivado de `AbstractUser`, con UUID. La elección concreta de autenticación queda pendiente.

Los campos de referencia serían:

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`. | Identificador de la cuenta. |
| `username` | `CharField(150)` / `varchar(150)` | Obligatorio, único. | Nombre de acceso. |
| `first_name` | `CharField(150)` / `varchar(150)` | Opcional. | Nombre o nombres. |
| `last_name` | `CharField(150)` / `varchar(150)` | Opcional. | Apellidos. |
| `email` | `EmailField(254)` / `varchar(254)` | Opcional en esta propuesta. | Correo electrónico. |
| `password` | `CharField(128)` / `varchar(128)` | Gestionado por Django. | Hash de contraseña y sus metadatos. |
| `is_active` | `BooleanField` / `boolean` | `True`. | Cuenta habilitada. |
| `is_staff` | `BooleanField` / `boolean` | `False`. | Acceso al administrador de Django, sujeto a permisos. |
| `is_superuser` | `BooleanField` / `boolean` | `False`. | Privilegios globales de Django. |
| `last_login` | `DateTimeField` / `timestamptz` | Automático, admite `NULL`. | Último inicio de sesión. |
| `date_joined` | `DateTimeField` / `timestamptz` | Fecha de alta. | Creación de la cuenta. |
| `groups` | M2M hacia `Group` | Opcional. | Grupos globales de Django. |
| `user_permissions` | M2M hacia `Permission` | Opcional. | Permisos globales individuales de Django. |

`groups` y `user_permissions` usan tablas intermedias, no columnas de lista. Referencia: [usuario de Django](https://docs.djangoproject.com/en/5.2/ref/contrib/auth/#user-model).

Ser `owner` de un árbol no convierte a nadie en `is_staff` o `is_superuser`. Los roles de árbol se consultan en `Gardener` y se aplican a cada operación sobre ese árbol.

Pendientes: confirmar esta base, si se accede por nombre de usuario o correo, y si el correo será obligatorio y único. La propuesta usa `AUTH_USER_MODEL`; no implica crear una segunda cuenta paralela a la autenticación de Django. [Personalización del usuario](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#using-a-custom-user-model-when-starting-a-project).

## 5. Tree — Árbol

La entidad y los campos `picture`, `description`, `documentation`, `created_by`, `updated_by`, `updated_at`, `visibility` y `status`, con las funciones descritas a continuación, están acordados. Los tamaños y los detalles técnicos de implementación son una propuesta.

Un árbol puede representar una familia, varias familias o una comunidad completa. No necesita tener una única persona raíz permanente.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`. | Identificador estable del árbol. |
| `name` | `CharField(200)` / `varchar(200)` | Obligatorio. | Nombre elegido por el creador, por ejemplo «El Árbol de San Andrés». |
| `picture` | `ImageField` / `varchar(100)` | Opcional. | Referencia a la imagen representativa del árbol, optimizada y almacenada en R2, que se muestra junto a su nombre y descripción en los listados del sitio. |
| `description` | `TextField` / `text` | Opcional. | Descripción breve de una o dos líneas para presentar el árbol en los listados. |
| `documentation` | `TextField` / `text` | Opcional; contenido extenso. | Documentación que aparece en la página del árbol: presentación detallada, historia, fuentes, criterios, instrucciones y enlaces a materiales externos. El editor de texto queda pendiente de elegir. |
| `visibility` | `CharField(7)` / `varchar(7)` | Obligatorio; valor predeterminado pendiente de definir. | Acceso a la consulta: `public` para cualquiera y `private` para usuarios con un registro `Gardener` en este árbol. |
| `status` | `CharField(8)` / `varchar(8)` | Obligatorio; valor inicial propuesto: `active`. | Estado del árbol: `active` permite editar según los permisos; `archived` conserva la consulta y suspende las ediciones del contenido. |
| `slug` | `SlugField(200)` / `varchar(200)` | Obligatorio, único en el sitio. | Segmento legible de su dirección web. |
| `created_by` | FK a `Gardener` / `uuid` | Asignado tras crear al jardinero propietario; admite `NULL`. | Jardinero que creó el árbol; columna `created_by_id`. Usa `SET_NULL` si después se elimina su participación. |
| `updated_by` | FK a `Gardener` / `uuid` | Inicializado al completar la creación y actualizado por la aplicación; admite `NULL`. | Jardinero que realizó la última modificación del árbol, sus contenidos o sus participaciones; columna `updated_by_id`. Usa `SET_NULL` si después se elimina su participación. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento de creación. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación del árbol, su contenido o sus participaciones, incluyendo personas, relaciones, biografías y sus autores, lugares, imágenes, audios, videos, documentos e historias. Se actualiza junto con `updated_by`. |

### Reglas

- El propietario se representa mediante `Gardener.role = owner`.
- La creación se realiza en una misma transacción: primero se registra el árbol con sus FK de atribución en `NULL`, después se crea su `Gardener` con rol `owner` y finalmente se asignan `created_by` y `updated_by` a ese jardinero.
- Ambas referencias de atribución deben pertenecer al propio árbol y son asignadas por la aplicación. La propiedad y los permisos se determinan mediante `Gardener.role`.
- Dos árboles pueden tener el mismo nombre. Si se adopta el `slug` propuesto, sus slugs sí deben diferenciarse.
- `visibility = public`: cualquiera puede consultar el árbol, incluso sin iniciar sesión y sin un registro `Gardener`.
- `visibility = private`: solo pueden consultarlo los usuarios con un registro `Gardener` en ese árbol, con rol `owner`, `editor` o `reader`.
- Ser `owner` o `editor` incluye permiso de consulta; no requiere una participación adicional como `reader`.
- La visibilidad pública permite consultar; la edición y administración requieren el rol correspondiente.
- Cambiar `visibility` corresponde al `owner` y conserva los registros `Gardener` existentes.
- Los únicos valores admitidos para `visibility` son `public` y `private`. Su valor predeterminado queda pendiente de decidir.
- `description` se muestra como presentación breve en los listados; `documentation` se muestra como contenido extenso en la página del árbol.
- `picture` permite identificar visualmente el árbol en los listados. Sus dimensiones y detalles de recorte quedan pendientes de definir.
- La elección del editor de `documentation` queda pendiente; su biblioteca y formato de edición no están definidos.
- Los únicos valores admitidos para `status` son `active` y `archived`.
- `status = active`: el contenido puede crearse, modificarse y borrarse según los permisos de `Gardener`.
- `status = archived`: el contenido se conserva para consulta y se suspenden sus ediciones. El `owner` puede reactivar el árbol cambiando su estado a `active`.
- `status` y `visibility` son independientes: archivar conserva la visibilidad del árbol, tanto pública como privada.
- Cambiar `status` corresponde al `owner` y conserva los registros `Gardener` existentes.
- Las operaciones que creen, modifiquen o eliminen datos del árbol, su contenido o sus participaciones deben actualizar `Tree.updated_by` y `Tree.updated_at`. Cambiar registros relacionados requiere que la aplicación actualice explícitamente ambos campos con el jardinero responsable y la fecha de la acción.
- La modificación, su entrada en `TreeActivity` y la actualización de `Tree.updated_by` y `Tree.updated_at` se guardan en la misma transacción. `created_by` y `created_at` conservan su asignación durante las ediciones.

## 6. Gardener

Representa la participación de un usuario en un árbol. Incluye los roles `owner`, `editor` y `reader`; el nombre no implica que todos los participantes puedan editar.

El nombre, las referencias y los roles están acordados. PK, tamaños, timestamps y comportamiento de borrado son propuestas técnicas.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`. | Identificador de la participación. |
| `user` | FK a `User` / `uuid` | Obligatorio. | Cuenta que participa en el árbol. Propuesta: `CASCADE` al eliminar la cuenta, sujeto a conservar propietario. |
| `tree` | FK a `Tree` / `uuid` | Obligatorio. | Árbol al que corresponde la participación. Propuesta: `CASCADE` al eliminar el árbol. |
| `role` | `CharField(10)` / `varchar(10)` | Obligatorio; sin valor predeterminado propuesto. | Rol: `owner`, `editor` o `reader`. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Inicio de la participación. |
| `updated_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now=True`. | Última modificación, por ejemplo del rol. |

### Roles y permisos

| Acción | `owner` | `editor` | `reader` |
| --- | --- | --- | --- |
| Consultar personas, historias, biografías, sus autores y lugares | Sí | Sí | Sí |
| Crear, modificar y borrar personas, relaciones, historias y archivos adjuntos | Sí | Sí | No |
| Crear, modificar y borrar biografías y sus autores | Sí | Sí | No |
| Crear, modificar y borrar lugares | Sí | Sí | No |
| Cambiar nombre, imagen representativa, descripción y visibilidad del árbol | Sí | No | No |
| Administrar colaboradores y sus roles | Sí | No | No |
| Eliminar el árbol completo | Sí | No | No |
| Archivar o reactivar el árbol | Sí | No | No |
| Consultar la bitácora de actividades del árbol | Sí | Sí | No |

La edición del contenido requiere `Tree.status = active`, además del rol correspondiente. La consulta respeta `Tree.visibility` tanto en árboles activos como archivados.

### Reglas

- Un solo registro `Gardener` por combinación `(user, tree)`: restricción única compuesta.
- El mismo usuario puede ser `owner` en un árbol y `editor` en otro.
- Un árbol debe conservar al menos un `owner`. No se puede borrar su última membresía propietaria ni cambiarle el rol sin asignar un sustituto.
- La eliminación de una cuenta debe resolver primero la propiedad de sus árboles; una cascada de membresías no garantiza esa regla.
- Permitir uno o varios propietarios simultáneos queda pendiente de confirmar.
- Se propone una restricción de valores válidos para `role`, además de las opciones del formulario.
- `reader` permite consultar un árbol privado sin editarlo. Consultar un árbol público no requiere un registro `Gardener`.
- Guardar el rol no aplica los permisos por sí mismo: las vistas y operaciones de edición deben comprobar la membresía del árbol correspondiente.

## 7. Person — Persona

Representa una ficha individual dentro de un árbol. Los campos definidos son los siguientes; las decisiones abiertas se indican al final de la sección.

### 7.1. Identidad, fechas y lugares

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable de esta ficha. |
| `full_name` | `CharField(200)` / `varchar(200)` | Obligatorio. | Nombre completo, sin exigir separación por nombres y apellidos. No es único. |
| `alias` | `CharField(50)` / `varchar(50)` | Opcional. | Apodo o nombre alternativo. |
| `date_of_birth` | `DateField` / `date` | Opcional; admite `NULL`. | Fecha completa de nacimiento cuando se conoce. |
| `place_of_birth` | FK a `Place` / `uuid` | Opcional; admite `NULL`. | Lugar donde nació, perteneciente al mismo árbol. `SET_NULL` al eliminar el lugar mediante Django: la ficha de la persona se conserva. |
| `date_of_death` | `DateField` / `date` | Opcional; admite `NULL`. | Fecha completa de defunción cuando se conoce. |
| `place_of_death` | FK a `Place` / `uuid` | Opcional; admite `NULL`. | Lugar donde falleció, perteneciente al mismo árbol. `SET_NULL` al eliminar el lugar mediante Django: la ficha de la persona se conserva. |
| `sex` | `CharField(1)` / `varchar(1)` | Opcional; opciones de `choices.Sex.choices`. | Sexo registrado. Los valores concretos no se pueden enumerar porque `choices.py` no está en este workspace. |

Los lugares de nacimiento y fallecimiento son independientes y pueden referirse al mismo lugar o a lugares diferentes. Se pueden registrar aunque se desconozca la fecha correspondiente; conocer una fecha tampoco obliga a conocer el lugar. La aplicación comprueba que cada lugar seleccionado pertenezca al mismo árbol que la persona.

### 7.2. Contenido histórico

| Campo | Tipo Django / PostgreSQL | Captura | Descripción |
| --- | --- | --- | --- |
| `interesting_facts` | `TextField` / `text` | Opcional. | Datos o hechos de interés. |
| `anecdotes` | `TextField` / `text` | Opcional. | Anécdotas relacionadas con la persona. |
| `sources` | `TextField` / `text` | Opcional; admite varias líneas. | Fuentes de la información registrada sobre la persona: documentos, libros, testimonios orales, archivos familiares, referencias y enlaces. |

Las biografías y autobiografías se almacenan en `PersonBiography`. Una persona puede tener varios textos, con autores y perspectivas diferentes.

`sources` permite documentar libremente la procedencia de la información de la ficha. Cuando sea posible, se indica qué dato respalda cada fuente. Su captura es opcional y cada árbol decide su nivel de rigurosidad.

### 7.3. Retratos

Ambos campos son opcionales y contienen referencias a imágenes procesadas, almacenadas en R2. Sin un `max_length` explícito, `ImageField` utiliza una referencia de hasta 100 caracteres.

| Campo | Tipo Django / PostgreSQL | Captura | Descripción |
| --- | --- | --- | --- |
| `portrait` | `ImageField` / `varchar(100)` | Opcional. | Retrato optimizado para representar a la persona en los resultados de búsqueda. |
| `tree_portrait` | `ImageField` / `varchar(100)` | Opcional. | Retrato optimizado para mostrarse dentro del nodo del árbol genealógico. |

Los retratos pueden generarse a partir de la misma fotografía o de fotografías diferentes. Agregar imágenes a la galería conserva los retratos elegidos. Sus dimensiones y detalles de recorte quedan pendientes de definir.

### 7.4. Relaciones y administración

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `tree` | FK a `Tree` / `uuid` | Obligatorio. | Árbol al que pertenece esta ficha. Comportamiento de borrado pendiente de decidir; se propone borrar las fichas al eliminar explícitamente el árbol. |
| `father` | FK a `Person` / `uuid` | Opcional; admite `NULL`. | Padre de sangre registrado. `SET_NULL` al eliminarlo mediante Django: la ficha del hijo se conserva. |
| `mother` | FK a `Person` / `uuid` | Opcional; admite `NULL`. | Madre de sangre registrada. `SET_NULL` al eliminarla mediante Django: la ficha del hijo se conserva. |
| `is_archived` | `BooleanField` / `boolean` | `False`. | Marca que la información debe dejar de mostrarse públicamente. Las consultas y vistas deben aplicar ese comportamiento. |
| `slug` | `SlugField(50)` / `varchar(50)` | Obligatorio, único en todo el sitio. | Identificador legible para la dirección de la ficha. |
| `metadata` | `JSONField` / `jsonb` | Opcional en validación; valor inicial `{}` mediante `default=dict`. | Metadatos auxiliares. No sustituye las relaciones ni las columnas principales. |
| `created_by` | FK a `Gardener` / `uuid` | Asignado por la aplicación al crear; admite `NULL`. | Jardinero que creó la ficha; columna `created_by_id`. Usa `SET_NULL` si después se elimina su participación, conservando la persona. |
| `updated_by` | FK a `Gardener` / `uuid` | Inicializado al crear y actualizado por la aplicación; admite `NULL`. | Jardinero que realizó la última modificación significativa de la ficha o sus contenidos; columna `updated_by_id`. Usa `SET_NULL` si después se elimina su participación. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento de creación de esta fila. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación significativa de los datos de la persona o sus contenidos asociados. Se actualiza junto con `updated_by`. |

### 7.5. Reglas de pertenencia y filiación

- Una persona histórica puede aparecer en árboles diferentes mediante registros independientes, con UUID distintos.
- Dentro de un árbol, una misma ficha puede aparecer en varias ramas o vistas, por ejemplo por antepasados compartidos.
- No se impone unicidad por nombre ni se fusionan automáticamente personas entre árboles.
- `father` y `mother`, cuando existan, deben apuntar a personas del mismo árbol. Una FK simple solo comprueba que el destino exista; esta condición necesita validación adicional.
- Los hijos de una persona se obtienen consultando los registros del mismo árbol cuyo `father` o `mother` apunta a ella.
- Para cada hijo, se identifica al otro progenitor: se toma `mother` cuando la persona consultada aparece como `father`, y `father` cuando aparece como `mother`.
- Los hijos se agrupan por el otro progenitor conocido. Los identificadores de esos progenitores se deduplican para obtener las personas con hijos en común que se muestran en la vista.
- Los hijos cuyo otro progenitor sea desconocido se conservan con ese campo en `NULL` y su filiación conocida. No se crean personas ficticias ni se atribuye una identidad compartida a varios progenitores desconocidos. Su presentación sigue la [sección 4.4 de las reglas visuales](reglas-arbol-v2.md#44-medios-hermanos-con-el-otro-progenitor-desconocido).
- La persona principal es el centro de la vista actual, no una propiedad fija de `Person` o `Tree`.

### 7.6. Atribución editorial y actualización

- Al crear la ficha, `created_by` y `updated_by` apuntan al jardinero que la registra. La aplicación los obtiene mediante la sesión autenticada; el usuario no los selecciona manualmente.
- `created_by` conserva su asignación durante las ediciones. `updated_by` identifica al jardinero que realizó la última modificación real y se actualiza junto con `Person.updated_at`.
- La asignación de ambas FK exige que el jardinero pertenezca al mismo árbol que la persona. La aplicación comprueba esta condición, el permiso de edición y `Tree.status = active` al realizar la acción.
- La actualización incluye cambios en los campos de `Person`, sus parentescos y retratos, además de la creación, modificación o eliminación de registros `PersonBiography`, `PersonPicture`, `PersonAudio`, `PersonVideo` y `PersonDocument` asociados a ella.
- Las operaciones sobre contenidos relacionados actualizan las fechas del propio registro afectado y requieren actualizar explícitamente `Person.updated_by` y `Person.updated_at`. La bitácora identifica al responsable de cada operación sobre el contenido.
- Editar un `Biographer` o un `Place` compartido genera su propia actividad y actualiza su atribución y fechas, además de `Tree.updated_by` y `Tree.updated_at`. La atribución y fecha de última modificación de las personas que lo referencian se conservan.
- Los guardados sin cambios reales conservan `updated_by` y `Person.updated_at`.
- El cambio, la atribución editorial de los registros afectados, `Person.updated_by`, `Person.updated_at`, `Tree.updated_by`, `Tree.updated_at` y su entrada en `TreeActivity` se guardan en la misma transacción. El mantenimiento de estos campos no genera actividades adicionales.
- Eliminar una participación `Gardener` deja en `NULL` las referencias `created_by` y `updated_by` que apuntaban a ella mediante `SET_NULL`; las personas y sus actividades se conservan. `TreeActivity.gardener_name` mantiene el nombre histórico del responsable de cada acción.
- Estos campos identifican a quienes registran y mantienen la ficha; la autoría de los textos se representa mediante `Biographer`.

### 7.7. Definiciones pendientes

| Tema | Definición pendiente |
| --- | --- |
| Fechas incompletas | Estructura para años solos, fechas parciales y aproximaciones, con su precisión explícita. No se debe inventar una fecha exacta. |
| Estado vital | Representación de persona viva, fallecida y estado desconocido. La ausencia de fecha de defunción no demuestra que esté viva. |
| Slug | Confirmar el alcance de unicidad y si la dirección de la ficha utiliza slug o UUID. |
| Procesamiento de imágenes | Dimensiones, formatos y ajustes de recorte para los retratos y las imágenes de galería. |
| Autoría de otros contenidos y revisiones | Atribución de relatos y documentos y eventual recuperación de versiones del contenido. Las actividades de edición se registran en `TreeActivity`. |
| Historias y fuentes | Estructura de relatos distintos de las biografías y su relación con documentos y fuentes opcionales. |
| Acceso inverso a hijos | Nombres de los accesores de Django para recorrer la descendencia. |

Los nombres y tipos de las columnas para fechas incompletas y estado vital quedan pendientes.

## 8. PersonBiography

Representa un texto biográfico sobre una persona. `is_autobiography` permite identificar los textos escritos por la propia persona biografiada.

El nombre, los campos y las relaciones están acordados. Se propone usar UUID como PK, conforme a la convención general.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable de la biografía. |
| `person` | FK a `Person` / `uuid` | Obligatorio. | Persona sobre la que trata el texto; columna `person_id`. Se propone `CASCADE` al eliminar la persona mediante Django. |
| `biography` | `TextField` / `text` | Obligatorio; admite varias líneas. | Contenido de la biografía o autobiografía. |
| `biographer` | FK a `Biographer` / `uuid` | Opcional; admite `NULL`. | Autor registrado del texto; columna `biographer_id`. Puede quedar vacío si se desconoce. El comportamiento al eliminar el autor queda pendiente de definir. |
| `is_autobiography` | `BooleanField` / `boolean` | Valor inicial propuesto: `False`. | Marca explícita de que el texto es una autobiografía. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se agregó el texto al sitio. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación real del texto, su biógrafo o su clasificación. |

### Reglas de biografías

- Una persona puede tener varias biografías, incluso del mismo autor.
- La pertenencia al árbol se obtiene mediante `person.tree`; la biografía no necesita una FK adicional a `Tree`.
- Si existe `biographer`, su `tree` debe coincidir con `person.tree`. Esta condición requiere validación adicional a las FK.
- `is_autobiography` se marca explícitamente; no se deduce comparando nombres. `Biographer.name` contiene la atribución escrita del autor.
- Si se desconoce al autor, `biographer` puede quedar en `NULL`.
- La consulta respeta `Tree.visibility`; crear, modificar o eliminar textos requiere el rol correspondiente y `Tree.status = active`.
- Agregar, modificar o eliminar una biografía se registra en `TreeActivity` como una actualización de su persona. `changes` identifica la biografía y los datos afectados.
- El autor del texto y el jardinero que lo incorpora pueden ser personas distintas; la actividad identifica al jardinero responsable.
- Las biografías conservan sus fechas y sus responsables se consultan en `TreeActivity`. Crear, modificar o eliminar una biografía actualiza también `Person.updated_by`, `Person.updated_at`, `Tree.updated_by` y `Tree.updated_at` junto con su actividad, en la misma transacción.
- Se propone mostrar los textos por `created_at` descendente. Esta fecha representa su incorporación al sitio; editar un texto conserva su orden de incorporación.

## 9. Biographer

Representa la atribución de autoría compartida por biografías de un mismo árbol. Puede identificar a una persona, una institución o una atribución colectiva.

El nombre, los campos y la pertenencia al árbol están acordados. Se propone usar UUID como PK; el tamaño del nombre es una propuesta técnica.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable del autor dentro del árbol. |
| `tree` | FK a `Tree` / `uuid` | Obligatorio. | Árbol al que pertenece el registro de autor; columna `tree_id`. Su comportamiento de borrado queda pendiente junto con las reglas de eliminación. |
| `name` | `CharField(200)` / `varchar(200)` | Obligatorio; sin unicidad por nombre. | Nombre del autor, institución o atribución colectiva. |
| `details` | `TextField` / `text` | Opcional; admite varias líneas. | Nacionalidad, años en que vivió, ocupación, relación con la persona biografiada, contexto y enlaces para conocerlo mejor. |
| `created_by` | FK a `Gardener` / `uuid` | Asignado por la aplicación al crear; admite `NULL`. | Jardinero que incorporó el registro al sitio; columna `created_by_id`. Usa `SET_NULL` si después se elimina su participación. |
| `updated_by` | FK a `Gardener` / `uuid` | Inicializado al crear y actualizado por la aplicación; admite `NULL`. | Jardinero que realizó la última modificación real de este registro; columna `updated_by_id`. Usa `SET_NULL` si después se elimina su participación. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se registró al biógrafo en el sitio. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Fecha de la última modificación real de sus datos, actualizada junto con `updated_by`. |

### Reglas de autores

- Un autor puede estar relacionado con varias biografías del mismo árbol. Sus datos se mantienen en un solo registro y sus modificaciones se reflejan en todas esas biografías.
- Cada árbol conserva su propia descripción del autor mediante registros independientes. Las biografías solo pueden utilizar autores de su propio árbol.
- Los nombres no son únicos: pueden existir autores homónimos.
- `Biographer` es independiente de `Person`, `User` y `Gardener`. Registrar un autor no crea una ficha genealógica, un nodo del árbol, una cuenta ni una participación.
- La consulta respeta `Tree.visibility`. Administrar autores requiere rol `owner` o `editor` y `Tree.status = active`.
- Crear, modificar o eliminar un autor se registra en `TreeActivity` con `target_type = biographer` y `target_id` igual al UUID del autor. Una edición del autor compartido produce una actividad sobre ese autor.
- Los cambios del autor, su propia atribución y fechas, su actividad, `Tree.updated_by` y `Tree.updated_at` se guardan en la misma transacción. La creación y edición siguen las reglas comunes de atribución editorial.
- La eliminación de autores y el tratamiento de las biografías que los referencian quedan pendientes de definir.

## 10. PersonPicture

Representa una imagen de la galería de una persona. Cada persona puede adjuntar tantas imágenes como necesite; el conjunto de sus registros forma su galería.

El nombre y los campos están acordados. Se propone usar UUID como PK, conforme a la convención general.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable de la imagen. |
| `person` | FK a `Person` / `uuid` | Obligatorio. | Persona a cuya galería pertenece; columna `person_id`. Se propone `CASCADE` al eliminar la persona mediante Django. |
| `picture` | `ImageField` / `varchar(100)` | Obligatorio. | Referencia a la imagen optimizada para la web, almacenada en R2. |
| `caption` | `TextField` / `text` | Opcional; admite varias líneas. | Descripción libre: contexto, personas que aparecen, fecha aproximada, procedencia y créditos. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se agregó el registro a la galería. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación real de la imagen o su descripción. |

### Reglas de galería

- Las imágenes se muestran por `created_at` descendente: primero las agregadas más recientemente.
- `created_at` representa la incorporación al sitio; la fecha en que se tomó la fotografía puede describirse en `caption`.
- Modificar una imagen o su descripción actualiza `updated_at` ante cambios reales y conserva su orden de incorporación.
- La pertenencia al árbol y los permisos se obtienen mediante `person.tree`; la imagen respeta la visibilidad y los roles de ese árbol.
- Las imágenes conservan sus fechas y sus responsables se consultan en `TreeActivity`. Agregar, modificar o eliminar una imagen actualiza `Person.updated_by`, `Person.updated_at`, `Tree.updated_by` y `Tree.updated_at`, junto con su actividad, en la misma transacción.
- La información descriptiva se escribe en `caption`. La autoría de las fotografías y sus fuentes quedan pendientes de un diseño específico; las actividades de edición se registran en `TreeActivity`.

### Procesamiento y almacenamiento de imágenes de personas

- R2 conserva los retratos y las imágenes de galería optimizados para la web. PostgreSQL guarda sus referencias.
- Las imágenes de galería conservan el encuadre completo con resolución suficiente para su consulta; las dimensiones y los formatos se definirán al implementar el procesamiento.
- Los archivos recibidos se utilizan temporalmente para generar las versiones necesarias y se descartan una vez procesadas y guardadas correctamente.
- La documentación del árbol y los enlaces a archivos externos se escriben en `Tree.documentation`.

## 11. PersonAudio

Representa una grabación de audio relacionada con una persona, como un testimonio o una entrevista. El formato acordado es M4A con audio AAC.

El nombre y los campos están acordados. Se propone usar UUID como PK, conforme a la convención general.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable del audio. |
| `person` | FK a `Person` / `uuid` | Obligatorio. | Persona a la que pertenece; columna `person_id`. Se propone `CASCADE` al eliminar la persona mediante Django. |
| `file` | `FileField` / `varchar(100)` | Obligatorio. | Referencia al archivo de audio almacenado en R2. |
| `caption` | `TextField` / `text` | Opcional; admite varias líneas. | Contexto de la grabación, participantes, fecha aproximada o procedencia. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se agregó el audio al sitio. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación real del archivo o su descripción. |

## 12. PersonVideo

Representa un video de la persona o relacionado con su historia. El formato acordado es MP4 con video H.264 y audio AAC cuando tenga sonido.

El nombre y los campos están acordados. Se propone usar UUID como PK, conforme a la convención general.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable del video. |
| `person` | FK a `Person` / `uuid` | Obligatorio. | Persona a la que pertenece; columna `person_id`. Se propone `CASCADE` al eliminar la persona mediante Django. |
| `file` | `FileField` / `varchar(100)` | Obligatorio. | Referencia al archivo de video almacenado en R2. |
| `caption` | `TextField` / `text` | Opcional; admite varias líneas. | Contexto del video, personas que aparecen, fecha aproximada o procedencia. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se agregó el video al sitio. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación real del archivo o su descripción. |

## 13. PersonDocument

Representa un documento relacionado con una persona, como un acta, una carta o un registro histórico. El formato acordado es PDF.

El nombre y los campos están acordados. Se propone usar UUID como PK, conforme a la convención general.

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable del documento. |
| `person` | FK a `Person` / `uuid` | Obligatorio. | Persona a la que pertenece; columna `person_id`. Se propone `CASCADE` al eliminar la persona mediante Django. |
| `file` | `FileField` / `varchar(100)` | Obligatorio. | Referencia al documento PDF almacenado en R2. |
| `description` | `TextField` / `text` | Opcional; admite varias líneas. | Explicación del contenido, contexto, fecha aproximada o procedencia del documento. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se agregó el documento al sitio. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Última modificación real del archivo o su descripción. |

### Reglas comunes de audio, video y documentos

- Cada registro pertenece a una sola persona. Su árbol y sus permisos se obtienen mediante `person.tree`; no necesita una FK adicional a `Tree`.
- Los archivos se almacenan en R2; PostgreSQL conserva sus referencias y los datos descriptivos.
- Cada conjunto se muestra por `created_at` descendente: primero los archivos agregados más recientemente.
- `created_at` representa la incorporación al sitio; la fecha del material puede describirse en `caption` o `description`.
- Cada archivo conserva sus fechas y sus responsables se consultan en `TreeActivity`. Modificarlo o editar su descripción actualiza `updated_at` ante cambios reales y conserva su orden de incorporación.
- La consulta de los archivos respeta `Tree.visibility`. Su creación, modificación y eliminación requieren el rol correspondiente y `Tree.status = active`.
- Agregar, modificar o eliminar un archivo se registra en `TreeActivity` como una actualización de su persona. La operación actualiza las fechas del contenido cuando corresponda, además de `Person.updated_by`, `Person.updated_at`, `Tree.updated_by` y `Tree.updated_at`, en la misma transacción.
- Los límites de cantidad por persona y tamaño por archivo quedan pendientes de definir para cada tipo. La validación y una eventual conversión automática de formatos se definirán al implementar las cargas.

## 14. Place — Lugar

Representa un lugar de cualquier país: una población, región, cementerio, hacienda u otro sitio. Cada árbol conserva sus propios registros de lugares y puede reutilizarlos en varias fichas de personas.

El nombre, los diez campos y la pertenencia al árbol están acordados. Se propone usar UUID como PK. El tamaño del nombre, la precisión y escala de las coordenadas y el comportamiento de borrado de `tree` quedan pendientes de concretar.

### 14.1. Campos

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador estable del lugar. |
| `tree` | FK a `Tree` / `uuid` | Obligatorio. | Árbol al que pertenece; columna `tree_id`. Su comportamiento de borrado queda pendiente de definir. |
| `name` | `CharField` / `varchar`, longitud pendiente | Obligatorio; sin unicidad por nombre. | Nombre descriptivo, incluyendo municipio, región o país cuando ayude a identificarlo. |
| `description` | `TextField` / `text` | Opcional; admite varias líneas. | Referencias de ubicación, nombres alternativos y aclaraciones para identificar y contextualizar el lugar o sus coordenadas. |
| `latitude` | `DecimalField` / `numeric`, precisión y escala pendientes | Opcional; admite `NULL`. | Latitud de la ubicación geográfica. |
| `longitude` | `DecimalField` / `numeric`, precisión y escala pendientes | Opcional; admite `NULL`. | Longitud de la ubicación geográfica. |
| `created_by` | FK a `Gardener` / `uuid` | Asignado por la aplicación al crear; admite `NULL`. | Jardinero que creó el registro; columna `created_by_id`. Usa `SET_NULL` si después se elimina su participación, conservando el lugar. |
| `updated_by` | FK a `Gardener` / `uuid` | Inicializado al crear y actualizado por la aplicación; admite `NULL`. | Jardinero que realizó la última modificación real; columna `updated_by_id`. Usa `SET_NULL` si después se elimina su participación. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento de creación del registro. |
| `updated_at` | `DateTimeField` / `timestamptz` | Inicializado al crear y actualizado por la aplicación. | Fecha de la última modificación real del lugar, actualizada junto con `updated_by`. |

### 14.2. Identificación y coordenadas

- El nombre es suficiente para registrar un lugar. Los nombres pueden repetirse y los UUID distinguen los registros.
- Un mismo lugar físico puede estar documentado mediante registros independientes en árboles diferentes.
- `latitude` y `longitude` se registran juntas o ambas quedan en `NULL`. La latitud debe estar entre −90 y 90 y la longitud entre −180 y 180 grados.
- Las coordenadas pueden representar una ubicación aproximada; su alcance se explica en `description`. El punto de una población representa su ubicación general y no el lugar exacto de un nacimiento o fallecimiento.
- `Person.place_of_birth` y `Person.place_of_death` solo pueden apuntar a lugares del mismo árbol. La aplicación valida esta condición además de las FK.
- Al eliminar un lugar mediante Django, ambas relaciones de las personas utilizan `SET_NULL`; sus fichas se conservan.

### 14.3. Permisos, atribución y actividades

- La consulta respeta `Tree.visibility`. Crear, modificar o eliminar lugares requiere rol `owner` o `editor` y `Tree.status = active`.
- La aplicación asigna `created_by` y `updated_by` mediante la sesión autenticada y comprueba que el jardinero pertenezca al árbol del lugar y tenga los permisos correspondientes.
- Al crear el registro, ambos campos apuntan al mismo jardinero. `created_by` conserva su asignación durante las ediciones; `updated_by` y `updated_at` cambian únicamente ante modificaciones reales.
- Eliminar una participación `Gardener` deja en `NULL` las referencias de atribución que apuntaban a ella mediante `SET_NULL`; el lugar y sus actividades se conservan.
- Crear, modificar o eliminar un lugar genera una actividad con `target_type = place`, `target_id` igual al UUID del lugar y `target_label` igual a su nombre al registrar la acción.
- El cambio, sus campos de atribución y actualización, la actividad, `Tree.updated_by` y `Tree.updated_at` se guardan en la misma transacción. Los guardados sin cambios reales conservan la atribución y la fecha de última modificación.
- Editar un lugar tiene como objetivo el propio `Place`; las personas que lo utilizan conservan sus campos de atribución y fechas de actualización.

## 15. TreeActivity

Representa una acción significativa realizada dentro de un árbol sobre `Tree`, `Person`, `Gardener`, `Biographer` o `Place`. Los cambios de imágenes y archivos se atribuyen al árbol o a la persona correspondiente; los cambios de biografías se atribuyen a su persona.

El nombre, los campos y las reglas están acordados. Los tamaños de texto son una propuesta técnica. La conservación de la bitácora al eliminar un árbol completo queda pendiente de decidir.

### 15.1. Campos

| Campo | Tipo Django / PostgreSQL | Captura o valor inicial | Descripción |
| --- | --- | --- | --- |
| `id` | `UUIDField` / `uuid`, PK | Automático: `uuid.uuid4`; no editable. | Identificador de la actividad. |
| `tree` | FK a `Tree` / `uuid` | Obligatorio; asignado por la aplicación. | Árbol al que pertenece. El comportamiento al eliminar el árbol completo queda pendiente. |
| `gardener` | FK a `Gardener` / `uuid` | Asignado al registrar la acción; admite `NULL`. | Jardinero que realizó la acción. Usa `SET_NULL` si después se elimina su participación, conservando la actividad. |
| `gardener_name` | `TextField` / `text` | Obligatorio; capturado por la aplicación. | Nombre del jardinero al realizar la acción. Se conserva como dato histórico aunque cambie su nombre o deje el árbol. |
| `action` | `CharField(10)` / `varchar(10)` | Obligatorio; sin valor predeterminado. | Acción: `created`, `updated` o `deleted`. |
| `target_type` | `CharField(16)` / `varchar(16)` | Obligatorio; sin valor predeterminado. | Tipo del registro afectado: `tree`, `person`, `gardener`, `biographer` o `place`. |
| `target_id` | `UUIDField` / `uuid`, sin FK | Obligatorio; capturado por la aplicación. | Identificador del registro afectado, conservado aunque se elimine. |
| `target_label` | `TextField` / `text` | Obligatorio; capturado por la aplicación. | Nombre o descripción del registro afectado en ese momento. |
| `changes` | `JSONField` / `jsonb` | Obligatorio; generado por la aplicación. | Valores anteriores y nuevos de los datos afectados. |
| `created_at` | `DateTimeField` / `timestamptz` | Automático: `auto_now_add=True`. | Momento en que se registró la actividad. |

### 15.2. Objetivos y acciones

| `target_type` | Registro identificado por `target_id` | Alcance |
| --- | --- | --- |
| `tree` | El propio `Tree`. | Nombre, imagen representativa, descripción, documentación, visibilidad y estado. |
| `person` | Una `Person` del árbol. | Datos personales, parentescos, biografías, retratos, imágenes de galería, audios, videos y documentos. |
| `gardener` | Una participación `Gardener` del árbol. | Incorporación de colaboradores, cambios de rol y retiro de su participación. |
| `biographer` | Un `Biographer` del árbol. | Creación, modificación o eliminación del registro compartido de autor y sus datos. |
| `place` | Un `Place` del árbol. | Creación, modificación o eliminación del lugar, su nombre, descripción y coordenadas. |

`gardener` identifica a quien realiza la acción. El objetivo puede ser otra participación: por ejemplo, el jardinero de Jorge cambia el rol del jardinero de Lucía.

Los cambios de `Tree.picture` tienen como objetivo el árbol. Agregar, modificar o eliminar un registro `PersonPicture`, `PersonAudio`, `PersonVideo` o `PersonDocument` tiene como objetivo su persona y se registra como `updated`; `changes` identifica el tipo de elemento, su UUID, la operación sobre él y los datos afectados.

Agregar, modificar o eliminar un registro `PersonBiography` tiene como objetivo su persona y se registra como `updated`; `changes` identifica el tipo de elemento, su UUID, la operación sobre la biografía y los datos afectados. Los cambios de `Biographer` o `Place` tienen como objetivo el propio autor o lugar, con `action = created`, `updated` o `deleted` según la operación y `target_label` igual a su nombre al registrarla.

### 15.3. Estructura de changes

Cada dato afectado contiene sus valores `before` y `after`:

```json
{
  "role": {
    "before": "reader",
    "after": "editor"
  }
}
```

| `action` | `before` | `after` |
| --- | --- | --- |
| `created` | `null`. | Valor registrado. |
| `updated` | Valor anterior. | Valor nuevo. |
| `deleted` | Valor que tenía el registro. | `null`. |

- Las modificaciones incluyen únicamente los datos que realmente cambiaron.
- Las creaciones y eliminaciones incluyen los datos relevantes para describir el registro.
- Para cada imagen, audio, video o documento afectado, `changes` identifica el modelo, el UUID del registro, la operación (`created`, `updated` o `deleted`) y los datos afectados. El jardinero responsable y su nombre histórico se obtienen de la propia actividad.
- Para cada biografía afectada, `changes` identifica `PersonBiography`, su UUID, la operación (`created`, `updated` o `deleted`) y los cambios de contenido, biógrafo o clasificación autobiográfica. La actividad conserva al jardinero responsable aunque después existan otras modificaciones de la persona.

### 15.4. Reglas de registro e integridad

- La aplicación identifica al jardinero mediante la sesión autenticada. Al realizar la acción debe existir su participación en el árbol y tener los permisos correspondientes.
- El jardinero y el objetivo corresponden al mismo árbol. Cuando `target_type = tree`, `target_id` coincide con `tree.id`.
- La existencia, el tipo y la pertenencia del objetivo se validan en la aplicación; `target_id` no tiene una FK que los compruebe. Para eliminaciones, la comprobación se realiza antes de borrar el registro.
- Una acción significativa produce una actividad. Modificar varios campos en un mismo guardado genera una entrada con todos esos cambios.
- Los guardados sin cambios reales y las actualizaciones puramente técnicas no generan actividades adicionales. El mantenimiento de los campos de atribución y fechas de los registros afectados, incluidos los resúmenes de `Person` y `Tree`, forma parte de la acción original.
- `gardener_name` y `target_label` se capturan al registrar la actividad y conservan su contenido aunque después cambien los nombres de los registros relacionados.
- La modificación, su actividad, las fechas de los registros afectados y sus campos de atribución cuando correspondan, `Tree.updated_by` y `Tree.updated_at` se guardan en una misma transacción. Las acciones que modifican una persona o sus contenidos incluyen también `Person.updated_by` y `Person.updated_at`; las de biógrafos o lugares actualizan su propia atribución y fechas cuando corresponda.
- La edición del contenido respeta `Tree.status`. Las acciones autorizadas de archivar y reactivar también se registran.
- Eliminar una persona, un autor de biografías, un lugar o retirar a un jardinero conserva las actividades, sus identificadores de objetivo y sus nombres históricos. La FK `gardener` puede quedar en `NULL`.

### 15.5. Consulta y conservación

- Los jardineros consultan las entradas, pero no las editan. Los datos históricos se conservan; el modelo contiene `created_at` como fecha de registro.
- La consulta inicial está habilitada para `owner` y `editor` del árbol; `reader` no tiene acceso a la bitácora. La visibilidad pública del árbol no convierte su bitácora en pública.
- Las actividades se muestran por `created_at` descendente, con filtros por jardinero, acción o registro afectado.
- La política de conservación al eliminar el árbol completo queda pendiente de definir, junto con el comportamiento de borrado de la FK `tree`.

## 16. Reglas generales de relaciones e integridad

- Se guardan vínculos directos. Abuelos, bisabuelos, hermanos, medios hermanos, nietos y bisnietos se calculan a partir de ellos; no necesitan tablas propias por nivel.
- Las agrupaciones de personas con hijos en común se deducen de `father` y `mother` dentro del mismo árbol.
- La estructura debe admitir padres desconocidos y antepasados compartidos entre ramas.
- Se propone impedir que alguien se registre como su propio progenitor y detectar ciclos de ascendencia. Compartir un antepasado entre ramas no constituye un ciclo.
- Estos controles comprueban coherencia del modelo; no exigen que el autor demuestre documentalmente cada parentesco.
- Cada autor puede registrar su versión de los hechos. Las fuentes y los documentos serán opcionales, según lo acordado.
- Los roles se aplican dentro de cada árbol, también al crear, modificar o borrar sus personas, relaciones, biografías, autores de biografías, lugares y archivos adjuntos.
- La consulta de un árbol privado, sus fichas, biografías, autores, lugares y archivos debe comprobar el acceso mediante `Gardener`; un árbol público permite consulta sin membresía.
- Eliminar un progenitor no debe eliminar automáticamente a sus hijos; se usa `SET_NULL`.
- Archivar una ficha y eliminarla son operaciones diferentes. El efecto de archivar sobre su presencia en el dibujo todavía debe definirse.
- Las posiciones de los nodos, franjas, colores, orden visual y persona principal se calculan para la vista. Las coordenadas geográficas se guardan en `Place.latitude` y `Place.longitude`.

Los comportamientos `CASCADE` y `SET_NULL` descritos corresponden a `on_delete` de Django. Deben revisarse junto con las reglas de autorización y conservación antes de implementar borrados.

## 17. Decisiones pendientes para completar el diagrama

| Tema | Qué falta decidir |
| --- | --- |
| Nombres | Nombres definitivos de `User`, `Tree`, `Person` y los atributos pendientes. `Gardener`, `PersonBiography`, `Biographer`, `PersonPicture`, `PersonAudio`, `PersonVideo`, `PersonDocument`, `Place`, `TreeActivity` con sus campos, `picture`, `description`, `documentation`, `created_by`, `updated_by`, `updated_at`, `visibility`, `status`, `place_of_birth`, `place_of_death`, `sources`, `portrait` y `tree_portrait` están acordados. |
| Autenticación | Base de `User`, identificador de acceso y requisitos del correo. |
| Visibilidad | Valor predeterminado de `Tree.visibility` al crear un árbol. |
| Propiedad | Uno o varios `owner`; flujo para transferir propiedad y eliminar cuentas. |
| Fechas | Estructura para fechas parciales, aproximadas y desconocidas. |
| Estado vital | Campo y reglas para vivo, fallecido o desconocido. |
| Imágenes de personas | Dimensiones, formatos y ajustes de recorte de retratos y galería. |
| Imagen del árbol | Dimensiones y ajustes de recorte de `Tree.picture` para los listados. |
| Audios, videos y documentos de personas | Límites de cantidad por persona y tamaño por archivo; validación y eventual conversión automática de formatos. |
| Editor de documentación | Biblioteca y formato de edición para `Tree.documentation`. |
| Historias y fuentes | Estructura de relatos distintos de las biografías y su relación con documentos y fuentes opcionales. |
| Presentación de biografías | Confirmar el orden propuesto por `created_at` descendente. |
| Eliminación de autores | Comportamiento de borrado de `Biographer.tree` y `PersonBiography.biographer`, y conservación de las atribuciones al eliminar autores. |
| Lugares | Longitud de `Place.name`, precisión y escala de las coordenadas y comportamiento de borrado de `Place.tree`. |
| Direcciones web | UUID o slugs; alcance de unicidad de los slugs de persona. |
| Borrado y archivo | Confirmar cascadas, referencias que se conservan y comportamiento público de las fichas archivadas. |
| Conservación de actividades | Política de conservación de `TreeActivity` y comportamiento de su FK `tree` al eliminar el árbol completo. |

## 18. Referencias

- [Modelos de referencia](models.py): implementación de referencia para algunos campos de `Person`.
- [Tecnologías del proyecto](tools-for-the-project.md): PostgreSQL, Django y almacenamiento R2.
- [Reglas del árbol visual](reglas-arbol-v2.md): distribución e interacción de la vista genealógica.
- [Campos de Django](https://docs.djangoproject.com/en/5.2/ref/models/fields/): tipos, opciones y referencias a archivos.
- [Transacciones de Django](https://docs.djangoproject.com/en/5.2/topics/db/transactions/): guardado conjunto de cambios, actividades, atribución editorial y fechas de los registros afectados y del árbol.

Las referencias a Django 5.2 documentan el comportamiento consultado; no fijan la versión del proyecto. Este documento no modifica `models.py` ni constituye una migración ejecutada.
