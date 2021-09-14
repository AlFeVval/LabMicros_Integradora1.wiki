# Práctica Integradora 1 - Temporizador de 3 minutos
## Descripción
Con los conocimientos adquiridos en la práctica 1 y 2, el alumno desarrollar ́a un temporizador de hasta 3 minutos (3 display de 7 segmentos, 1 para los minutos y dos para los segundos).  Deberá tener tres botones(push bottoms). Uno de ellos es para pausar la cuenta, el otro para iniciar el temporizador o reiniciar la cuenta y el tercero es para precargar un valor de inicio de conteo.
### Material
* Protoboard
* PIC18F4550
* 3 Display 7 segmentos
* 3 push buttom
Preguntas y resultados1.  
¿Cómo garantizas que los retardos son de aproximadamente 1 segundo?2.  Presenta el diagrama de flujo del programa desarrollado
Para realizar el retardo aproximado de un segundo se hace uso de tres variables auxiliares que nos dan control en un triple bucle anidado, considerando un cristal de 4MHz y que cada instrucción la lee en 1us, quiere decir que tiene que llegará a hacer 1000 instrucciones para hacer un espacio de tiempo de un segundo. Claro aquí estamos haciendo múltiples decodificaciones y otras cuentas para el control del temporizador en si mismo, por lo que decidí usar una variación de 100ms para dichas instrucciones y el espacio pueda ser lo más aproximado.

Presenta el diagrama de flujo realizado.
Como tal no realicé ninguno, puesto que la meta era bastante clara. Esta era alcanzar el millón de instrucciones y simplemente me decanté por la siguiente tabulación proporcionada por Excel

![image](https://user-images.githubusercontent.com/88679162/133241586-ac60c1d3-76fa-4c7b-8791-a9920c4cd054.png)

Si tuviera que detallar un proceso formal sería el siguiente:

![image](https://user-images.githubusercontent.com/88679162/133241676-84d00bf6-c4b0-4271-9268-888485abb007.png)

Tomando en cuenta que para llegar al ciclo tm3, necesita pasar por los otros tres ciclos, esto hace que la resta sea 3xn (en este caso 115), lo cual nos daría un total de 345 instrucciones. Después para tm2, es similar, cambiando sólo en el numero de instrucciones que tiene que pasar, en este caso las n (recordando que son 115) y finalmente el numero que sintetiza todo, tm1. El cual se encarga de dar esa ganancia extra que necesitamos. Por lo que en resumen el numero de instrucciones es de 15(115)(708) siendo un aproximado de 0.6 segundos

La forma que decidí esto fue un poco a gracias a prueba y error. Me di cuenta que configurándolo a 1M de instrucciones, por cada 5 segundos de temporizador real se retrasaba 2, por lo que decidí invertirlo y restarle la diferencia, que en resumen es 1s - 2/5s = 3/5s aproximadamente 0.6 s
