## Traducir
### Weblate
[Weblate](http://www.weblate.org) es una herramiena web para traducción de proyectos con control de versiones integrado. Lo he subido a [Opensfift](https://www.openshift.com/) y usarlo es bastante fácil.
Primero tienes que crearte una cuenta o acceder a traves de tu cuenta de Facebook, Google y/o Github. En el menú superior had click en Proyectos y luego en FireJamendo y luego otra vez en FireJamendo en la pagina del  proyecto. Puedes editar una tradución y/o añadir una nueva.

[Ir a Weblate](http://weblate-firejamendo.rhcloud.com)

### Manual
Traducir FireJamendo es bastante fácil.
La carpeta `data` contiene los idiomas disponibles. Para añadir una nueva traducción tienes que crear un nuevo fichero llamado `*.properties`, donde `*` es el código del lenguaje (`es` para el español, `en-US` para el ingles estadounidense, etc). Lo más rápido es usar uno existente como plantilla.

El texto tras  **=** es la cadena a traducir. Por ejemplo:

> stream_error = An error occurred while getting the stream.

Su equivalente en español seria:

> stream_error = Ocurrió un error al obtener el stream

## Subir la traducción
Para subir la nueva traducción (o actualizar una existente), necesitas crear un fork de este proyecto, añadir o editar la traducción, subir los cambios y enviar una autorización para mezclar los cambios. Si no sabes como hacerlo lee [esta guia](https://help.github.com/articles/merging-a-pull-request/).

Otra opción es ponerte en contacto conmigo y pedir mi correo electrónico para enviarme los cambios por esta vía, si bien recomiendo hacerlo como se indica arriba.