# Nivel de acabado
El microservicio de Upload aspira al nivel de acabado del nivel de hasta 9 puntos. Para ello se han implementado todos los requisitos del nivel hasta 5 puntos, además de 5 características del microservicio avanzado y 3 de la aplicación basada en microservicios avanzada, además de la básica.

El objetivo de este microservicio es gestionar las imágenes de los productos, encargándose de realizar las peticiones correspondientes al almacenamiento de datos en Cloud, en nuestro caso, Google Photos. De igual forma, debe ofrecer al resto de servicios, las imágenes y URLs correspondientes.

A continuación, se listan las características implementadas:
 <ul>
<li>Nivel hasta 5 puntos:</li> 
<ul>
<li>El backend debe ser un API REST tal como se ha visto en clase implementando al menos los métodos GET, POST, PUT y DELETE y devolviendo un conjunto de códigos de estado adecuado.</li>
<li>La API debe tener un mecanismo de autenticación.</li>
<li>Debe tener un frontend que permita hacer todas las operaciones de la API (este frontend puede ser individual o estar integrado con el resto de frontends).</li>
<li>Debe estar desplegado en la nube y ser accesible en una URL.</li>
<li>La API que gestione el recurso también debe ser accesible en una dirección bien versionada.</li>
<li>Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas.</li>
<li>Debe tener persistencia utilizando MongoDB u otra base de datos no SQL.</li>
<li>Validación de los datos antes de almacenarlos en la base de datos (por ejemplo, haciendo uso de mongoose).</li>
<li>Se debe utilizar gestión del código fuente y mecanismos de integración continua.</li>
<li>Debe haber definida una imagen Docker del proyecto.</li>
<li>Debe haber pruebas unitarias implementadas en Javascript para el código del backend utilizando Jest(el  usado  en  los  ejercicios)o Mocha  y  Chai  o  similar.</li>
<li>Debe haber pruebas de integración con la base de datos.</li>
</ul>
<li>Nivel hasta 9 puntos:</li>
<ul>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
</ul>
</ul> 
­* * Microservicio avanzado:
­* * *Implementar un frontend con rutas y navegación.
­­* * *Uso del patrón materialized view para mantener internamente el estado de otros microservicios.
­­* * *Tener el APIREST documentado con swagger.
­­* * *Implementación de un mecanismo de autenticación basado en JWT o equivalente.
­­* * *Utilizar algún otro tipo de almacenamiento de datos en cloud como Amazon S3.
­­* * Aplicación basada en microservicios:
­­* * *Interacción completa entre todos los microservicios de la aplicación integrando información.
­­* * *Tener un front end común que integre los front  ends de  cada  uno  de  los microservicios. Cada pareja debe ocuparse, al menos, de la parte específica de su microservicio en el front end común.
­­* * *Hacer uso de un sistema de comunicación asíncrono mediante un sistema de cola de mensajes para todos los microservicios. Si no es para todos, debe justificarse de forma razonada.
­­* * *Implementación de un mecanismo de autenticación homogéneo para todos los microservicios.
