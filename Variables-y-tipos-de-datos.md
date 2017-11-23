> Puedes encontrar toda la documentación de P5.js aquí: [P5 Reference](https://p5js.org/reference/)
## Tipos de datos.
Javascript define 6 tipos de datos primitivos:
* **boolean** - booleano. `true` y `false`
* **null**. Palabra clave especial que denota un valor null
* **undefined** - indefinido. Valor no definido
* **number** - número. 29 o 1.5
* **string** - cadena de texto. “hola mundo”
* **symbol**

Y uno complejo:
* **object** - objeto

Según cómo los lenguajes de programación manejan los distintos tipos de datos se pueden dividir en:  
* Dinámica o estáticamente tipados
* Fuerte o débilmente tipados  

Javascript es un lenguaje dinámica y débilmente tipado. Esto significa que no tienes que especificar el tipo de dato de una variable cuando la declaras, y los tipos de datos son convertidos automáticamente de acuerdo a lo que se necesite en la ejecución del script. 

## Variables
Una variable almacena un dato en la memoria para poder usarlo más tarde. 
Javascript tiene palabras reservadas que no se pueden usar para nombrar variables porque ya tienen una función asignada, como `if`, `new`, `case`, `class`, `return`, ... (Es fácil darse cuenta porque la IDE le da un color distinto a esas palabras)

### Ámbito de una variable
Cuando declaras una variable fuera de una función, esta es llamada **variable global**, porque esta disponible para cualquier otro código en el documento actual. Cuando declaras una variable dentro de una función, esta es llamada **variable local**, porque está disponible solo dentro de esa función.

### Práctica 02
Declara algunas variables e imprímelas en consola. Prueba a declarar variables globales y variables locales.  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica02/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica02)

### Práctica 03
Crea variables para almacenar colores y úsalas para colorear figuras.  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica03/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica03)

### mouseX y mouseY
[mouseX](https://p5js.org/reference/#/p5/mouseX) es una variable que viene definida por P5 que almacena la posición horizontal del ratón en cada momento.  
[mouseY](https://p5js.org/reference/#/p5/mouseY) es una variable que almacena la posición vertical del ratón en cada momento.

### Práctica 04
Juega con mouseX y mouseY para dibujar cosas interactivas usando la función `draw()`. Prueba a cambiar `background()` de `setup()` a `draw()` para ver qué efecto tiene en cada caso.  

[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica04/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica04)  
<img src="https://github.com/pingaprogramadoras/introP5/blob/master/docs/practica04/myCanvas.jpg" width="250"/>

[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica04bis/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica04bis)   
<img src="https://github.com/pingaprogramadoras/introP5/blob/master/docs/practica04bis/myCanvas.jpg" width="250"/>

### Práctica 05
Prueba a complejizar la práctica anterior añadiendo Mouse Events como [mousePressed()](https://p5js.org/reference/#/p5/mousePressed) o [mouseDragged()](https://p5js.org/reference/#/p5/mouseDragged)  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica05/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica05)

### Práctica 05 bis
Usando la práctica anterior, prueba a usar mouseX y mouseY para alterar el tamaño y el color, y aprende nuevos eventos como [mouseOut()](https://p5js.org/reference/#/p5.Element/mouseOut) o [keyPressed()](https://p5js.org/reference/#/p5/keyPressed)
 
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica05bis/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica05bis)

### Práctica 06
Usa una variable para mover un círculo horizontalmente en el lienzo.  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica06/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica06)
