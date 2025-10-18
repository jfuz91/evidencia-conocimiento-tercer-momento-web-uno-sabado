1.1.** ¿Qué es el **Call Stack** en JavaScript? 

R/ El Call Stack (o pila de llamadas) en JavaScript es una estructura de datos que el motor de JavaScript utiliza para llevar el control del orden en que se ejecutan las funciones.
Es como si necesitaras preparar una ensalda en un restaurante, a medida que se realiza una tarea o una funcion sen van sacando de la fila de tareas. si haces una ensalada primero lavas las frutas o verduras, luego las cortas y luego preparas la ensalada. en conclucion con la analogia cada orden seria una funcion, la cocina seria el call stack, cada funcion se realiza a la vez, si una funcion llama a otra esta se pone encima y si termina una funcion se saca de la fila. 

1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código?

R/ El error Maximum call stack size exceeded (tamaño máximo de la pila de llamadas excedido) significa que el Call Stack se llenó, es decir, JavaScript intentó agregar más funciones a la pila de las que puede manejar. El programa se queda atrapado en una secuencia infinita de llamadas, sin terminar ninguna.

function infinito() {
  infinito(); // la función se llama a sí misma sin detenerse
}

infinito();
