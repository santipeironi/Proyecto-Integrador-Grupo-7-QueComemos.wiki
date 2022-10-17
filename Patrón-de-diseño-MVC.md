-La View (que sería el cliente o sea nuestro navegador web que renderiza la página con HTML, CSS y JS) interactúa con el Controller (el servidor, nuestro backend hecho con Python que tendrá un pequeño CRUD para cada elemento cuya información necesite ser modificada). El Model (nuestra database) conservará los datos de los locales y reseñas. 
La View le pide información al Controller, él le pide la información al Model y si la encuentra se la da al Controller para que el View pueda mostrarla.
En Views van las distintas páginas web que usará nuestro sitio. Básicamente según el Mapa del Sitio que creamos, cada item se puede más o menos trasladar a una View.
En Model irán los datos de los objetos y la lógica junto con los servicios que vamos a usar.
Cada módulo técnicamente es un archivo o una carpeta con varios archivos relacionados entre ellos.
Por ejemplo, un Modelo sería Restaurante.py que tendrá los datos de una Clase que se necesita para añadir un restaurante a nuestra página.

Views
Página de inicio: quecomemos.com
La barra de navegación en el sector superior de la página tendrá:
-Logo de nuestro sitio en la esquina izquierda
-Un enlace a nuestro sitio de Wordpress 
-Un enlace a Contacto
-Botón de Registrarse
-Botón al final de la esquina derecha de Iniciar Sesión.
*El logo lo diseñamos luego.
*El enlace a Wordpress llevará a un sitio externo que construiremos luego.
*El enlace a Contacto llevará a la View de quecomemos.com/contacto que contendrá nuestras redes sociales (Facebook y número de WhatsApp para hablarnos) y un formulario de contacto que mande a nuestro correo electrónico del sitio apretando un botón.
*El botón de Registrarse llevará a quecomemos.com/registro para crearnos una cuenta.
*El botón de Iniciar Sesión llevará a quecomemos.com/login y contendrá un formulario para ingresar el correo electrónico y contraseña.  En caso de no tener cuenta habrá un enlace que lleve a quecomemos.com/registro para poder crearse una. 

*Debajo de la barra va un carrusel de Bootstrap con imágenes de promociones.

*Debajo de eso irá un botón grande para Buscador con un estilo así para buscar una ciudad determinada. Los restaurantes que aparezcan en esa ciudad estarán ordenados primero por valoración y cantidad de opiniones, si tienen un mismo valor entonces alfabéticamente, y si no tienen valoración todavía también alfabéticamente. 
Puede buscar por provincia primero (tener cargado al menos un restaurante de cada provincia).
Cada provincia tendrá al menos una ciudad a su nombre (preferentemente su capital o ciudad más turística?)

*Al final de todo va un footer.

*Si hacemos una búsqueda en la zona del Buscador nos llevará a otra View quecomemos.com/locales que que se modificará de forma dinámica según los filtros que apliquemos.
*Seleccionar un local nos llevará a una View con la información del local que sería  quecomemos.com/locales/nombrelocal
*Cada Local tendrá una foto de portada que lo represente, el nombre del local debajo, horarios, contacto, etc.
Debajo de la información del Local irá una opción con un botón Agregar reseña y abajo podremos ver reseñas que ya dejaron otros usuarios.
*El botón Agregar reseña nos llevará a la View quecomemos.com/locales/nombrelocal/agregar-resena. Esta View tendrá íconos de 5 tenedores, cada uno valiendo 2 puntos pudiendo dar un máximo de 10 puntos si seleccionamos los 5 y un mínimo de 2 puntos si seleccionamos uno solo. 
Debajo de los tenedores irá un pequeño título que resuma la reseña o dé una opinión general.
Abajo del título irá un cuadro de texto donde podremos poner todos los detalles que queramos para nuestra reseña.
Tendrá dos botones:
-El 1ro Publicar creará y pondrá la reseña en el local.
-El 2do Volver borrará todos los datos ingresados y volverá atrás.
Una vez que la reseña esté publicada NO se podrá EDITAR.
Puede ser borrada sólo por el usuario que la creó. 
Otros usuarios NO podrán realizar comentarios sobre ellas.


Nuestro flujo de MVC consistiría en una View que sería la página principal y otras más, algo reflejado en el repositorio de GitHub con el boceto HTML que tenemos de la página. 

*Varios Controller serán creados próximamente en Python. Estimo que serán:
-1 Controller para crear Usuarios nuevos.
-2 Controller para la autenticación de datos ingresados en el Login llamado AuthController.py con una clase Mensaje.py para mostrar mensajes de aviso y confirmación al usuario.
-3 Controller para la View de quecomemos.com/locales que nos traiga locales a través de filtros.
-4 Controller para la View de quecomemos.com/locales/nombrelocal que nos traiga la información de un local específico (y también editarla).
-5 Controller para la View de quecomemos.com/locales/nombrelocal/agregar-resena que sea capaz de agregar la reseña a la base de datos y dejarla vinculada a un local específico.

*Los Model serán:
-1 Usuario.py
-2 Local.py
-3 Mensaje.py
-4 Resena.py 
-5 Formulario.py
-6 Email.py

-¿Cómo agregaremos los locales a nuestra página?
Vamos a crear dos tipos de usuarios, uno tendrá privilegios sólo para crear reseñas, y el otro sólo tendrá privilegios para tener locales de comida a su nombre.
Registrarse como Usuario sería hacer un registro común en la zona de quecomemos.com/registro.
Registrarse como Local esta en una opción del menú de quecomemos.com/registro que llevará a un formulario en la View quecomemos.com/registro-local donde se deberán llenar algunos datos como:
+Foto representativa del local
+Nombre del local
+Descripción del local que indique qué comida venden y qué formas de pago aceptan
+Dirección (podría estar incrustado con Google Maps)
+Horarios (opcional)
+Redes sociales (opcional)
+Número de contacto (opcional)
Si los responsables del local quieren editar la información del local tendrán que contactar a los administradores por medio del formulario de Contacto.