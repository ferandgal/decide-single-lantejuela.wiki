### Estructura de un commit

`<tipo>` : `<asunto>`<br>
<línea en blanco><br>
`<cuerpo>`<br>
<línea en blanco><br>
`<pie>`


### Tipo
El tipo corresponderá a una de las siguientes categorías:

* feat (nueva funcionalidad)
* fix (corrección de bugs)
* docs (actualización de documentación)
* refactor (refactorización de código)
* test (incorporación o modificación de tests)
* conf (modificación de archivos de configuración)

### Asunto

Se incluirá una breve descripción del problema que se ha tratado y que debe de comenzar con un verbo en infinitivo. Al final de ésta, se deberá de referenciar a la issue de la siguiente manera: `#<ID_issue>`

### Cuerpo

Se incluirá una explicación indicando **qué** cambios se han realizado respecto a la versión anterior existente en el repositorio, usando verbos en participio

### Pie

**Únicamente** se usará en el último commit de una issue, para su cierre automático de la forma: `Closes #<ID_issue>`

### Ejemplo

Para un commit de funcionalidad, un posible commit podría ser:

------------------------------------------------------------------------------

feat : Crear interfaz para votación SI/NO #4

Implementado el formulario para la votación junto con todas las validaciones,
y una página intermedia en la que se puede seleccionar que tipo de votación
que queremos crear.

Closes #4

------------------------------------------------------------------------------