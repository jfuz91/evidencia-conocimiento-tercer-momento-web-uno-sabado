1.1.** ¿Qué es el **Call Stack** en JavaScript? 

R/ El Call Stack (o pila de llamadas) en JavaScript es una estructura de datos que el motor de JavaScript utiliza para llevar el control del orden en que se ejecutan las funciones.
Es como si necesitaras preparar una ensalda en un restaurante, a medida que se realiza una tarea o una funcion sen van sacando de la fila de tareas. si haces una ensalada primero lavas las frutas o verduras, luego las cortas y luego preparas la ensalada. en conclucion con la analogia cada orden seria una funcion, la cocina seria el call stack, cada funcion se realiza a la vez, si una funcion llama a otra esta se pone encima y si termina una funcion se saca de la fila. 

1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código?

R/ El error Maximum call stack size exceeded (tamaño máximo de la pila de llamadas excedido) significa que el Call Stack se llenó, es decir, JavaScript intentó agregar más funciones a la pila de las que puede manejar. El programa se queda atrapado en una secuencia infinita de llamadas, sin terminar ninguna.

function infinito() {
  infinito(); // la función se llama a sí misma sin detenerse
}

infinito();

**2.1.** ¿Qué es un **"callback"** en JavaScript?

R/ Es una función que se pasa como argumento a otra función, y que se ejecuta después de que algo ocurra. Se utilizaban principalmente para manejar tareas que no se ejecutan de inmediato, es decir, tareas asíncronas. Es como si se hiciera un pedido en una pizzeria (alli se inicia la tarea), el pizzero sigue trabajando en otros pedidos y cuando tiene la pizza lista te llama, este seria el callback. Como js es de un solo hilo necesita de estos para que cuando realice una tarea que puede tardar el programa no se bloquee y pueda seguir trabajando.


**2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**.

R/
getUser(1, function(user) {
  getPosts(user.id, function(posts) {
    getComments(posts[0].id, function(comments) {
      showData(user, posts, comments);
    });
  });
});

Como se necesita el resultado de un callback para continuar con la siguiente tarea se vuelve dificil de leer y entender, cualquier pequeño cambio rompe todo el flujo, y como todo depende de todo se complica mucho el asunto.

**3.1.** ¿Qué es una **API** ? 

R/ (siglas de Application Programming Interface, o Interfaz de Programación de Aplicaciones)
Permite que dos programas o sistemas diferentes se comuniquen entre sí. Es el mesero en un restaurante, el cliente pide algo de comer (orden en la app), este la lleva a la cocina (servidor) y luego se lleva la comida (respuesta).

 **3.2.** ¿Qué es una **API REST**? 

 R/ Una API REST organiza la comunicación entre cliente y servidor usando las reglas de la web (HTTP), identificando los recursos con URLs y gestionándolos con métodos estándar como GET, POST, PUT y DELETE.

  **3.3.** ¿Qué es un **Endpoint**? 

  R/ Es una dirección específica (URL) dentro de una API a la cual puedes hacer una petición para obtener, crear, actualizar o eliminar información. El endpoint es /api/character/2 representa el acceso al personaje con ID 2 dentro del recurso character. la API devuelve un objeto JSON con los datos del personaje.

**3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client**

R/ Son herramientas para probar y trabajar con APIs. Permiten enviar peticiones HTTP (como GET, POST, PUT, DELETE) y ver las respuestas que devuelve el servidor, sin necesidad de programar código. Su funcion principal es probar, analizar y depurar los endpoints de una API.

**3.5. Códigos de Estado HTTP:** 

R/ **Codigos (100-199):** pertenecen a la categoría de respuestas informativas. Su propósito es indicar que la solicitud del cliente fue recibida correctamente, pero que el servidor aún está procesándola o necesita continuar con la comunicación antes de dar una respuesta final.

   **Codigos (200-299):** Pertenecen a la categoría de respuestas exitosas.
Su propósito es indicar que la solicitud del cliente fue recibida, entendida y procesada correctamente por el servidor.

   **Codigos (300-399):** Indican que el cliente debe realizar una acción adicional para completar la solicitud. Generalmente, esto significa que el recurso solicitado se encuentra en otra ubicación, o que el servidor sugiere una nueva dirección para acceder a él.

   **Codigos (400-499):** Representan errores del cliente. Significa que la solicitud enviada al servidor tiene un problema: algo está mal con los datos, la URL, la autenticación o el formato del pedido.

   **Codigos (500-599):** Indican que el servidor encontró un problema al procesar la solicitud, aunque el cliente sí la envió correctamente. El error no está en el navegador o en el cliente, sino en el servidor o en el código interno de la aplicación.
   
4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript?

R/ Una promesa es un objeto en JavaScript que representa una operación que aún no ha terminado, pero que lo hará en el futuro (ya sea con éxito o con error).Por ejemplo, cuando haces una petición a una API, no obtienes la respuesta de inmediato, el servidor necesita tiempo para responder. Mientras tanto, JavaScript sigue ejecutando otras cosas y la Promesa se resuelve cuando llega la respuesta.

Sus estados son:

pending (pendiente): Es el estado inicial. La operación aún no ha terminado, ni con éxito ni con error.

fulfilled (cumplida): La operación se completó correctamente y la Promesa devuelve un valor (resultado).

rejected (rechazada): La operación falló y la Promesa devuelve una razón o error.

* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? 

R/ Las Promesas permiten encadenar operaciones asíncronas de manera ordenada y legible, usando los métodos .then(), .catch() y .finally(). En lugar de anidar funciones dentro de funciones, puedes encadenar los pasos linealmente

.then():  Se ejecuta cuando la promesa se cumple correctamente (fulfilled), permite acceder al resultado de la promesa y encadenar otras.

.catch(): Se ejecuta cuando la promesa falla (rejected), Permite manejar errores sin necesidad de anidar try...catch.

.finally(): Se ejecuta siempre, sin importar si la promesa se cumplió o falló
Sirve para limpiar o realizar acciones finales (cerrar conexiones, mostrar mensajes, etc.).

**5.1.** ¿Qué son las palabras clave **`async`** y **`await`**?

R/ async: se coloca antes de una función para indicar que siempre devolverá una Promesa.
   await: se usa dentro de una función async para esperar a que una Promesa se resuelva (sin usar .then()).

   El Código es más limpio, con apariencia secuencial, Manejo simple con try...catch, Puedes usar if, for, while, etc., dentro de funciones async sin complicaciones.

**5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? 

R/ No cambia cómo funcionan las Promesas, solo te permite escribirlas de forma más bonita y natural.

**5.3.** Tomando como base el código de la pregunta 2.2. reescríto utilizando la sintaxis `async/await` y un bloque `try...catch`

getUser(1, function(user) {
  getPosts(user.id, function(posts) {
    getComments(posts[0].id, function(comments) {
      showData(user, posts, comments);
    });
  });
});
