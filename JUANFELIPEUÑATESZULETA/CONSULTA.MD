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


