Puedes encontrar toda la documentación de P5.js aquí: [P5 Reference](https://p5js.org/reference/)

![Sistema de coordenadas](https://github.com/pingaprogramadoras/introP5/blob/master/images/sistema-coordenadas.jpg)

rect() es una función y toma 4 argumentos (4 números)

## setup() y draw()
```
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
[Ejemplo](https://github.com/pingaprogramadoras/introP5/tree/master/practicas/practica00)

## Color
Notaciones más comunes en programación para colores:
* **HEX** Hexadecimal. Ej:  #0f1ad8
* **RGB** red, green, blue (rojo, verde, azul). Ej: rgb(15, 26, 216)
* **HSL** hue, saturation, lightness (matiz, saturación, luminosidad). Ej: hsl(237°, 87%, 45%) 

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
[Ejemplo](https://github.com/pingaprogramadoras/introP5/tree/master/practicas/practica01)