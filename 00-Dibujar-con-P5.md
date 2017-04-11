# Dibujar con P5
[P5 Reference](https://p5js.org/reference/)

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

## Color
Notaciones más comunes en programación para colores:
* HEX Hexadecimal. Ej:  #0f1ad8
* RGB por red, green, blue (rojo, verde, azul). De 0 a 255. Ej: rgb(15, 26, 216)
* HSL por hue, saturation, lightness (matiz, saturación, luminosidad). Ej: hsl(237°, 87%, 45%)

Herramientas para gestionar los colores
* [Color Picker de google (sencillo)](https://www.google.es/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#safe=off&q=colorpicker)
* [Color Picker de Mozilla Developer](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Colors/Color_picker_tool)
* [Color Theory (avanzado)](https://tallys.github.io/color-theory/#start)

### Funciones básicas para manejar colores
[background() - color del fondo](https://p5js.org/reference/#/p5/background)  
[fill() - color de relleno](https://p5js.org/reference/#/p5/fill)  
[noFill() - sin relleno](https://p5js.org/reference/#/p5/noFill)  
[stroke() - color del borde](https://p5js.org/reference/#/p5/stroke)  
[noStroke() - sin borde](https://p5js.org/reference/#/p5/noStroke) 

