# La idea de este apartado es ir dejando plasmado lo que relevamos de esta pagina: ventajas, desventajas, cosas a "imitar", cosas a descartar, cosas a mejorar. Lo que se nos ocurra.

* El sitio es visualmente atractivo.
* Solo la imagen de fondo es atractiva. La visual y diseño de los campos no esta buena.
* La carga del sitio es un poco lenta a veces.
* Cuando me logueo no tengo una información de mi usuario, no hay opción para desloguear, nada.
* No tiene una sección de ayuda.
* No lo pude analizar a fondo, pero se me hace que la navegacion entre secciones no esta bien manejada.
* En relacion al punto anterior, no tiene una interfaz de navegacion clara. Un "home". Nada.
* En la documentacion que nos paso Maxi, el apartado entrega va a mejorar se supone. Tener en cuenta esas mejoras para aplicar.
* En el apartado entrega al principio solo nos aparece un menu buscar. No aclara ni por cual campo se debe buscar
* No deberia haber solo un buscador, tambien tendria que haber una lista tipo historial con los ultimos registros ingresados en el sistema. Le facilita la vida al usuario.
* El buscador se puede mejorar por uno mas moderno. Mientras el usuario tipea puede autocompletarse con el campo que puede estar buscando
* Cuando buscas por apellido, te devuelve una lista con corredores. Dicha lista no tiene headers.
* En esta lista, no esta el campo "Sexo". Si bien uno se da cuenta el sexo de una persona por su nombre, es un campo que deberia estar. Cabe aclarar que cuando ves los detalles del corredor si aparece el sexo.
* Se supone que el modulo entrega te permite modificar datos del corredor, si es que alguno esta mal. No te permite modificar todos los datos y esto habria que evaluarlo cuidadosamente: queremos que se modifiquen desde ahi los datos? De hacerlo, necesitamos asegurar la consistencia de los datos en toda nuestra base(algo obvio pero que hoy no debe estar ocurriendo ya que no tienen una base centralizada)
* El calendario fecha de emision de un apto fisico me deja elegir un dia posterior al dia actual.
* Cuando entrego un dorsal, no hace un control de numero. Le puse algo asi como 9999999999999999999 y me dejo guardarlo y despues en dorsal te aparece 2147483647 que es el maximo numero permitido para un campo Int32. Es un detalle, pero no deberia pasar.
* Por que el dorsal lo ingresa manualmente una persona? Teniendo las cosas centralizadas, quizas el dorsal lo podria asignar aleatoriamente el sistema. Maxi dijo que esta todo coordinado para no repetir dorsales entre organizadores, habria que ver eso.
* En el apartado Configuracion de Asistencia te deja elegir que el sistema no controle dorsales repetidos. Por que?
* En el stock de remeras, hay una remera con stock -1. Como paso eso????
* En la nueva version parece que van a incluir un lector de codigo de barras. En principio ahi estamos en desventaja, pero se puede ir pensando que vuelta darle para competirle a eso. (Se me ocurre algo con el celular de cada operador, en definitiva es un codigo QR publicado a una web, no hace falta que el celular tenga ninguna app ni ningun sistema y suprimis el gasto de comprar un lector. Pero lo podemos pensar mejor)
* Hay una seccion Ranking donde se rankea cada sucursal. Cual es el criterio de ranking y para que lo usan?

Voy a agregar detalles que no se especifiquen más arriba: 
- La web nunca me deslogueo (si o si tiene que tener login / logout / tiempo de expiración del login inactivo)
- Si achicamos el zoom recién se puede ver un menú en la parte inferior y el boton de SALIR. 
- Al finalizar el sitio debería tener información de contacto, ayuda, acerca de nosotros. De manera ordenada y no molesta 
para el usuario. Independientemente de que esta sección no la vean los corredores / usuarios, debe estar, porque es 
publicidad para nosotros mismos y hasta pueden ponerse en contacto con nosotros. 
- ¿quien da de alta los kits en el stock?
- hay que determinar si esta sección del sitio tiene que administrar inscripciones, yo creo que no. La sección de EDITAR INSCRIPCIÓN dentro de ASISTENCIA, entra en un loop infinito cuando intentas modificar una inscripción. Un ejemplo más de la mala navegación. 
- Algo que creo que es a imitar es la parte de las estadísticas de stock, se podría pensar en alertas de umbral excedido. 
Igualmente si se inscribieron 100 personas y se compraron 100 kits, no debería haber inconvenientes. 
Tengo la captura de la pantalla actual acerca de las estadísticas, habría que pensar bien en los campos que se necesitan.
- Descargue los tres excel que deja sacar de EXPORTAR DATOS, tal vez la info sea falsa, dudo que puedan armar un script para ir generando tanta data. Son más de 7mil contactos. 
- Creo que hay que mantener el tema de los usuarios con categoría de admin, operador, y usuario standar, para que solo los habilitados puedan despachar por ejemplo, otros administrar datos (pensar bien en esto), se puede generar una auditoria sobre que usuario despacho tal kit, todo esto se aloja en la base.
Si Maxi vende el servicio solamente de entrega de kits, van a tener que pasarle un csv con la gente anotada a la carrera, un csv con un formato que nosotros definamos, para que el pueda hacer una carga masiva y pueda despachar los kits. 
Estos datos se van a alojar en la base, pero estos usuarios no van a haberse logueado nunca en la web, no tiene usuario en la web, tal vez nos falten datos. ¿que pasa si despues uno de ellos entra a la web y se registra? El campo dni por ejemplo va a ser repetido.
- Creo que el apartado Ranking sirve para identificar en que lugar se despacharon mas kits. Tal vez se pueda sumar esta info en la sección estadísticas. 
- La estadísticas del stock por talle de remera, puede estar en el apartado estadísticas. 
- Tal vez haya que pensar la forma de auditar cuantos kits entregó cada operados, para mantener el control de stock y que no puedan robar kits. 
- La sección productos es inutilizable, tampoco se me ocurre para que puede servir. 
- En el apartado de estadísticas, tal vez tenga que existir una opción que sea "CARGAR STOCK", para que puedan subirlo con un csv (pensar otra vez en quien sube los kits disponibles o comprados y de que forma lo hace, tal vez tenga que existir la opcion de ir cargando de a uno los kits, y tbm una carga masiva por csv)
 

