# Mirlo, desarrollando un cliente twitter básico en Android

Últimas Novedades
-----------------
Recientemente (23-Oct-2016) se migró el codebase de Mirlo para ser empleado en Android Studio, debido a que Google discontinuó el soporte a Eclipse ADT en favor del Android Studio - IDE oficial para desarrollar en la plataforma. 

Preliminares
------------

Esta aplicación para móviles Android es parte del laboratorio de Seminario 2 - AUS - IPS. El objetivo es poder desarrollar desde cero una aplicación empleando los conocimientos adquiridos del [API de Android](http://developer.android.com/develop/index.html).

Ejemplos de código y diapositivas se encuentran en el [repositorio de Seminario 2: Apps móviles con Android](https://github.com/patok/apps-moviles-con-android/wiki).

Cuenta en Twitter a emplear, idea a desarrollar.

Librerías externas
------------------
* Twitter4j [twitter4j.org](http://twitter4j.org/)

Documentación
-------------
* [Twitter API docs](https://dev.twitter.com/overview/documentation)

Ejercicio
---------

Primera parte
-------------

* Importar el proyecto Mirlo ([release Base](https://github.com/patok/Mirlo/releases/tag/0.1.0)).
nota: al importar el proyecto es probable que salten errores relacionados con compatibilidad de versiones, es recomendable es ese caso seguir la guía detallada sobre configuración de esas librerías (https://developer.android.com/intl/es/tools/support-library/setup.html)
* Ejecutar el ejemplo de consola: TestTwitter4jLib.java; es una programa que sirve de ejemplo de empleo de la librería Twitter4J que imprime algunos datos obtenidos de Twitter en consola (nada que ver con el proyecto Android), contiene la clase estática TwitterTest. La HomeActivity debe estar prácticamente vacía, y se plantea mostrar el home timeline del usuario en la view.

nota para usuarios Eclipse:  atención a las propiedades de *TestTwitter4jLib.java*: en Properties > Run/Debug settings > New ,  se debe seleccionar la solapa y elegir JRE un entorno de ejecución de JVM standard

* utilizar el método *TwitterTest.buildHomeTimelineOutput()* para mostra en el TextView (que es hijo de un ScrollView) el resultado de obtener el timeline desde el servicio de Twitter. Emplear una implementación de AsyncTask para obtener los datos en background, y setear el texto en TextView en el thread principal ([release AsyncTask](https://github.com/patok/Mirlo/releases/tag/0.2.0)).

pregunta: si se ejecuta la AsyncTask desde el método onCreate(), desde que otro método del ciclo de vida de un activity se puede emplear?


Segunda parte
-------------

* Convertir  los datos de un tweet a una representación mas completa y agradable, usando tal vez una ListView ([release ListView](https://github.com/patok/Mirlo/releases/tag/0.3.0)), para cada item consistiendo de una imagen miniatura y el texto del tweet.

* Utilizando un Adapter ([release StatusAdapter](https://github.com/patok/Mirlo/releases/tag/0.4.0)), cómo harían para descargar la imagen y setear el thumbnail? ([release Bitmap LRU cache](https://github.com/patok/Mirlo/releases/tag/0.6.0))
* cómo detectar distintas elementos como links? contenido multimedia? referencias a usuarios? etc
* cómo diseñarían la vista de detalle de cada item de la lista? que información adicional tiene cada tweet?
* cómo harían para traer los datos de los tweet  anteriores (sólo estamos mostrando los últimos 20) ?

Tercera Parte
-------------

* Usar SharedPreferences para almacenar los tokens de authentication (ya que aún no tenemos implementada el workflow de autenticación de la app - [release Preferences](https://github.com/patok/Mirlo/releases/tag/0.7.0))
* Emplear una bbdd SQLite de nombre tweets.db, diseñar le esquema de acuerdo a los datos que se necesitan para mostrar los tweets ([release DBHelper](https://github.com/patok/Mirlo/releases/tag/0.8.0))
* Leer y escribir tweets en la bbdd ([release Read & Write DB](https://github.com/patok/Mirlo/releases/tag/0.9.0))

Cuarta Parte
-------------
* Usar el menú de opciones para vincular HomeActivity con PrefsActivity ([release Prefs Menu](https://github.com/patok/Mirlo/releases/tag/0.10.0)).

Quinta Parte
------------
* Refactorizar HomeActivity, mover objetos comunes a una clase Application ([release New App](https://github.com/patok/Mirlo/releases/tag/0.11.0)).
* Incorporar el uso de un Service para actualizar los tweets en la bbdd desde twitter.com, periódicamente. Brindar la posibilidad de arrancar/parar el servicio desde un menú ([release Service](https://github.com/patok/Mirlo/releases/tag/0.12.0)).

nota: qué pasa cuando arrancamos un servicio que está previamente en ejecución? de qué manera se puede prevenir este comportamiento no deseado?

nota 2: actualmente los tweets se están mostrando con el mismo orden natural que en la bbdd, o sea por _id en orden ascendente, cómo deberíamos modificar la query para hacerlo por fecha de manera descendente de forma de mostrar los mas recientes arriba?

nota 3: de qué manera puede "refrescar" los tweets en la ListView de la HomeActivity cuando efectivamente hay nuevos tweets en la bbdd?

Sexta Parte
-----------

* Utilizar la herencia de estilos para que AppTheme herede de Theme.Holo.Light, a su vez seteando sus propios atributos de color de fondo.
* Ver los efectos de aplicar estilos a una View individualmente, diferencias con la aplicación sobre la Application o ACtivity. (ver [release Styles & themes](https://github.com/patok/Mirlo/releases/tag/0.13.0))