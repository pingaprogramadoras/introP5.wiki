> Puedes encontrar toda la documentación de P5.js aquí: [P5 Reference](https://p5js.org/reference/)

![Sistema de coordenadas](https://github.com/pingaprogramadoras/introP5/blob/master/images/sistema-coordenadas.jpg)

rect() es una función y toma 4 argumentos (4 números)

## setup() y draw()
```javascript
function setup () {
  // cosas que queremos que ocurran una sola vez al iniciarse el programa
}

function draw () {
  // cosas que queremos que ocurran continuadamente
}
```

## Funciones básicas para dibujar formas
Primero necesitamos un lienzo y lo conseguimos con la siguiente función
[createCanvas()](https://p5js.org/reference/#/p5/createCanvas)   
### 2D primitives shapes
[ellipse()](https://p5js.org/reference/#/p5/ellipse)  
[line()](https://p5js.org/reference/#/p5/line)  
[point()](https://p5js.org/reference/#/p5/point)  
[rect()](https://p5js.org/reference/#/p5/rect)  
[triangle()](https://p5js.org/reference/#/p5/triangle)  

El orden de las sentencias es muy importante porque determina el orden en el que se dibujan las cosas

### Imprimir en consola
Herramienta fundamental para ayudarnos a encontrar errores.  
[print()](https://p5js.org/reference/#/p5/print) es una función de la librería P5.js y por lo tanto solo funciona dentro de `setup()` o `draw()`.  
También podemos usar la función propia de javascript `console.log()` en cualquier otra parte del código.  

## Práctica 00
Dibujar distintas figuras en el canvas usando sólo `setup()`  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica00/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica00)

## [Colores en la web](https://es.wikipedia.org/wiki/Colores_web)
Notaciones más comunes en programación para colores:
* **HEX** Hexadecimal. Ej:  #0f1ad8
* **RGB** red, green, blue (rojo, verde, azul). Ej: rgb(15, 26, 216)
* **HSL** hue, saturation, lightness (matiz, saturación, luminosidad). Ej: hsl(237°, 87%, 45%)
* Colores estándar. Ej: 'red', 'blue', 'coral', 'aquamarine', 'steelblue', etc. 

Herramientas para gestionar los colores
* [Color Picker de google (sencillo)](https://www.google.es/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#safe=off&q=colorpicker)
* [Color Picker de Mozilla Developer](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Colors/Color_picker_tool)
* [Color Theory (avanzado)](https://tallys.github.io/color-theory/#start)

### Funciones básicas para manejar colores
[background()](https://p5js.org/reference/#/p5/background) - color del fondo  
[fill()](https://p5js.org/reference/#/p5/fill) - color de relleno    
[noFill()](https://p5js.org/reference/#/p5/noFill) - sin relleno  
[stroke()](https://p5js.org/reference/#/p5/stroke) - color del borde  
[noStroke()](https://p5js.org/reference/#/p5/noStroke) - sin borde  
[color()](https://p5js.org/reference/#/p5/color) - para crear un color  

En el taller vamos a usar fundamentalmente RGB. RGB consigue el color que queremos mezclando cierta cantidad de rojo, de verde y de azul.
![RGB](https://github.com/pingaprogramadoras/introP5/blob/master/images/rgb-peq.png)  
El rango de la cantidad de cada color que queremos mezclar va de 0 a 255 (256 valores).  
0 significa ausencia de color. 255 es la cantidad máxima de ese color.  
Ejemplo para hacer un relleno en rojo: fill(255, 0, 0)  

## Práctica 01 
Añadir colores a la práctica 00  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica01/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica01)

## Práctica 01 bis  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica02bis/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica02bis)

### Funciones variádicas
Son funciones de [aridad](https://es.wikipedia.org/wiki/Aridad) indefinida, es decir, que toman un número variable de argumentos.  
Veamos como ejemplo la función [fill()](https://p5js.org/reference/#/p5/fill).  
En la documentación vemos que puede tomar un solo argumento, tres, o cuatro.  
Esto se escribe así: `fill(v1,[v2],[v3],[a])`. Los corchetes indican que son argumentos opcionales.
* Si le damos un solo argumento y es un número, estamos definiendo un gris donde 0 es negro, 255 es blanco, y cualquier número intermedio un gris.
* Si le damos tres argumentos, estamos indicando la cantidad de Rojo, Verde y Azul que queremos mezclar.
* Si le damos 4 argumentos, además del color, estamos indicando con el cuarto parámetro el grado de transparencia.



