Welcome to the ProyectoFinal wiki!

Nombre de la aplicación: 
 Técnico en Programación 

Funda Vida 

2023 

Integrantes: 

-Marianna Montoya 

-Ivonne Granados 

-Emma Gaitan 

Profesor: Esteban Rosales Mora 

Proyecto Final: Primera parte 10% 

Fecha de Entrega: jueves 28 de septiembre 
 Restaurante Pura Vida 

 

Contenido del Proyecto final -Primera Parte: 

Documento descriptivo de la aplicación a realizar. 

Lista de historias de usuario respectivas. 

Script de la base de datos realizada. 

Enlace del repositorio remoto (aunque esté vacío). 

 

Objetivo del Proyecto: 

Su sistema debe ser una aplicación web desarrollada con el lenguaje C# utilizando el modelo MVC y el framework de .NET Core, la cuál debe contar con una conexión a la base de datos (creada por usted mismo/a) que permita gestionar la información suministrada por el usuario a través de la interfaz gráfica. Dicha aplicación deberá estar alojada en un repositorio remoto en Github, el cuál deberá contar con commits realizados por cada uno de los miembros del grupo. Se hará uso de la metodología SCRUM para la elaboración del proyecto final, por lo que deberá realizar las respectivas historias de usuario necesarias para el desarrollo de su aplicación. 

 

Visión del Proyecto: 

La visión que se tiene para el Restaurante Pura Vida es mediante esta metodología ágil. Desarrollarle una aplicación que facilite al usuario hacer reservaciones en el restaurante comida típica. Al acceder a la página, el usuario puede escoger la sede del restaurante que desee visitar. Así mismo, escoger la fecha, la hora, como también, la mesa con la cantidad de espacios que necesite y la locación. Además, contara con una sección para visualizar el menú y la posibilidad de registrarse a la página por medio de un usuario. 

 

 

Misión del Proyecto: 

Una app que sea sencilla de usar. 

Que su funcionamiento vaya de acuerdo al cronograma de los pendientes. 

Tener una app de tareas que destaque entre los demás, por su facilidad, su familiaridad y por su buen funcionamiento. 
Historias de usuario: 

Las historias de usuario son un recurso que se utiliza para describir o medir la utilidad para un usuario de un producto o servicio. Por lo que, para nuestra app, se crearon las historias de usuario pensadas desde la perspectiva del cliente y que es lo que a estos les gustaría obtener de la app. 

 <html>
<body>
<!--StartFragment-->

Historia 1: Restaurante Pura Vida
--
Como un: | Usuario
Quiero: | Poder ver los detalles del restaurante, al entrar tendré fácil acceso a toda la información de restaurante y las opciones de reserva disponibles.
Con el fin: | De poder reservar en mi restaurante favorito y poder ver las opciones de reserva disponibles para ese restaurante.
Criterios de Aceptación: | Lograr agendar las reservaciones de forma efectiva

<!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment-->

Historia 2: Restaurante Pura Vida
--
Como un: | Usuario
Quiero: | Hacer una reserva a una fecha/ hora especifica y recibir la confirmación de reserva.
Con el fin: | Evitar largas filas y perdida del tiempo.
Criterios de Aceptación: | Lograr generar una base de datos, capaz de guardar las reservaciones con la fecha y la hora.

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment-->

Historia 3: Restaurante Pura Vida
--
Como un: | Usuario
Quiero: | Poder cancelar las reservas, que hago en la aplicación del restaurante.
Con el fin | Tener el poder de cancelar/eliminar una reservación si es necesario.
Criterios de Aceptación: | Poder añadir la función cancelar/eliminar a las reservaciones.

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><div class="OutlineElement Ltr SCXW212781847 BCX8" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="TableContainer Ltr SCXW212781847 BCX8" style="margin: 2px 0px 2px -5px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; position: relative; display: flex; justify-content: flex-start;">

Historia 4: Restaurante Pura Vida
--
Como un: | Usuario
Quiero: | Acceder al menú disponible con anticipación, ya sea en el restaurante o antes de llegar
Con el fin: | Conocer los distintos precios y variedad de comida que ofrece el restaurante, sin tener que interactuar físicamente con el restaurante.
Criterios de Aceptación: | Que se pueda ver en la vista controlador, la sección de Menú con los platillos y precios.

</div></div><div class="OutlineElement Ltr SCXW212781847 BCX8" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow: visible; cursor: text; clear: both; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="Paragraph SCXW212781847 BCX8" xml:lang="ES-ES" lang="ES-ES" paraid="958213294" paraeid="{72e1f6e4-477a-49f2-9a08-6f9bcfa1f2d7}{136}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; overflow-wrap: break-word; white-space: pre-wrap; font-weight: normal; font-style: normal; vertical-align: baseline; font-kerning: none; background-color: transparent; color: windowtext; text-align: left; text-indent: 0px;"><span data-contrast="auto" xml:lang="ES-ES" lang="ES-ES" class="TextRun SCXW212781847 BCX8" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-variant-ligatures: none !important; font-size: 12pt; line-height: 19.425px; font-family: &quot;Times New Roman&quot;, &quot;Times New Roman_EmbeddedFont&quot;, &quot;Times New Roman_MSFontService&quot;, serif;"><span class="NormalTextRun SCXW212781847 BCX8" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent;"></span></span><span class="EOP SCXW212781847 BCX8" data-ccp-props="{&quot;134233117&quot;:false,&quot;134233118&quot;:false,&quot;201341983&quot;:0,&quot;335551550&quot;:1,&quot;335551620&quot;:1,&quot;335559685&quot;:0,&quot;335559737&quot;:0,&quot;335559738&quot;:0,&quot;335559739&quot;:160,&quot;335559740&quot;:259}" style="margin: 0px; padding: 0px; user-select: text; -webkit-user-drag: none; -webkit-tap-highlight-color: transparent; font-size: 12pt; line-height: 19.425px; font-family: &quot;Times New Roman&quot;, &quot;Times New Roman_EmbeddedFont&quot;, &quot;Times New Roman_MSFontService&quot;, serif;"> </span></p></div><!--EndFragment-->
</body>
</html>
Sprint(	Proyecto Final): 

Sprint Planning (8 h) 

Daily Scrum (15 min) 

Sprint Review (4 h) 

Sprint Retrospective (3h) 

Base de datos: 

Base de Datos-Restaurante Pura Vida 

Tabla Clientes 

-Registro: 

Usuario y Contraseña de Usuario 

-Consulta de Usuario 

-Inicio de Sesión 

-Error de Contraseña 
Tabla Reservaciones 

-Vista de Reservaciones Disponibles 

-Agendar una mesa con el usuario/ código 

-Eliminar/Cancelar Reservación 

-Vista de Mesas: 

-Cantidad de Personas: 2 a 6 personas 

 

Localización de la Mesa: 

-Planta alta 

-Planta Baja 

-Terraza 

Tabla Sedes 

-Sede de San José 

-Sede de Escazú 

-Sede Curridabat 