# 30/08/22
## Aprendiendo a Manejar
Después de leer las bitácoras correspondientes a la semana pasada el grupo de tutores entendió que no comprendimos demasiado, por eso se vuelve a explicar ROS en la cátedra, siendo ahora más interactivo al no solo decir qué es y cómo se hace tal cosa, sino ademas mostrarnos.
Luego de este repaso se nos plantea el desafio, debemos crear un nodo de ROS que se suscriba al tópico donde publica el Joystick del Duckiebot y publique en el tópico de las ruedas, para eso usamos lo programado la semana anterior y los conocimientos entregados por el equipo de tutores.
Para finalizar, luego de completar el desafio, manejamos nuestro Duckiebot a Duckietown y, con mucha concentración y practica, logramos pasar el test de conducir.
## Experiencia
Si bien la cátedra se logro entender mucho mejor que la anterior, aun así fue un poco aburrida y al parecer no solo para mi, al ver a mis compañeros la mayoría estaba echado en los asientos correspondientes.
El desafio no fue de mucha dificultad, sin embargo nos topamos con varios inconvenientes. Al querer manejar el robot por primera vez notamos que una rueda no respondía a ningún comando, el cable del motor se había cortado por lo que Olave lo soldó rápidamente, luego funcionó pero notamos que las ´indicaciones´ que recibía el joystick eran confusas pues habíamos confundido los ejes y mandábamos el eje vertical de mismo a la velocidad omega y el vertical a velocidad v. Después de arreglar esto notamos que la Patoneta retrocedia cuando el mando estaba en equilibrio, esto lo entendimos como consecuencia de el rango usado (-10,10) por lo que cambiamos ambos rangos, velocidad v y omega, a (-1,1), dando cuenta que con este rango ya no retrocedía solo pero al momento de doblas lo hacía muy lento. Finalmente dejamos el rango de v en (-1,1) y el rango de omega en (-10,10).
## Aprendizaje
Se reforzó el nuevo conocimiento de ROS. Aprendimos a manejar el Duckiebot según la programación que l
![Captura de Pantalla 2022-09-04 a la(s) 01 54 27](https://user-images.githubusercontent.com/111811377/188298083-6c536afb-6376-46c6-9576-9545096b5eeb.png)
e dimos.