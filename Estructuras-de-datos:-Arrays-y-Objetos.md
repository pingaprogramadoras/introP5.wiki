> Puedes encontrar toda la documentación de P5.js aquí: [P5 Reference](https://p5js.org/reference/)

Una estructura de datos es una colección de datos. Los datos se pueden organizar de diferentes maneras en una colección, dando lugar a diferentes estructuras de datos. 

## Arrays
Un array nos permite almacenar múltiples datos en una sola variable. Su característica principal es que los datos están ordenados. A cada elemento en un array se le asigna un índice.  
Para crear un array usamos corchetes y separamos sus elementos con comas:  
```javascript
var miArray = []; // Array vacío
var edades = [18, 35, 7, 47, 39]; // array de números
var frutas = ['pera', 'plátano', 'naranja'] // array de strings
var misc = ['calabaza', 4, true, 39.2, -3]; // un array puede contener distintos tipos de datos
var misc2 = [edades, frutas, 'Pedro', 'Juana']; // los elementos de un array pueden ser otros arrays u objetos
```
#### Acceder a un elemento del array
Podemos acceder a los elementos de un array a través de su índice. **El índice del primer elemento es el 0.** 
```javascript
var edades = [18, 35, 7, 47, 39];
console.log(edades[0]); // imprime en consola 18
console.log(edades[2]); // imprime en consola 7
```
En programación es muy habitual empezar a contar en `0`. Por lo tanto, si quiero por ejemplo el **quinto** elemento de un array, tengo que pedirle el elemento con índice **4**. 

#### Modificar (o añadir) un elemento del array

Podemos modificar un elemento del array asignándole un valor de la siguiente forma. (Esto nos permite también añadir valores al array, pero existe otro método que vamos a ver a continuación.)
```javascript
var numeros = [1, 2, 3, 4, 5];
numeros[2] = 7;
console.log(numeros); // imprime en consola [ 1, 2, 7, 4, 5 ]
```

#### Propiedades y métodos del array

El array posee una serie de propiedades y métodos que vienen incorporados y que son muy útiles. 

**length**

Nos da la longitud (número de elementos) del array. 

```javascript
var numeros = [3, 5, 19];
console.log(numeros.length); // 3
```

**push()**

Añade un nuevo elemento al final del array.

```javascript
var arr = [30, 10, 0];
arr.push(true);
console.log(arr.length); // 4
console.log(arr); // [30, 10, 0, true]
```

**indexOf(elem)**

Devuelve el índice del elemento dado. Si no lo encuentra, nos devuelve -1.

```javascript
var array = [2, 5, 9];
var index = array.indexOf(2); // 0
index = array.indexOf(7); // -1
```

### Práctica 12
Usa uno o varios arrays para cambiar las propiedades de algunas formas. Por ejemplo, el diámetro de un círculo, su color... Si quieres puedes usar la función [mousePressed()](https://p5js.org/reference/#/p5/mousePressed) para iterar por el array cada vez que hagas click con el ratón.  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica12/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica12)

### Práctica 13
Usa un array para encapsular los argumentos de un color. Si quieres puedes usar la función [random()](https://p5js.org/reference/#/p5/random) para obtener diferentes valores en cada iteración del `draw()` loop. Usa [saveCanvas()](https://p5js.org/reference/#/p5/saveCanvas) para guardar los resultados de tu sketch en una imagen.  
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica13/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica13)

<img src='https://github.com/pingaprogramadoras/introP5/blob/master/practicas/practica13/myCanvas.jpg' width='600'/>

## Objetos

Un Object en javascript es como un contenedor de propiedades. Es un conjunto de parejas de nombre de propiedades y valores.  
```javascript
var alicia = {
  nombre: 'Alicia',
  edad: 30,
  altura: 1.65,
  colorFavorito: 'turquesa',
  padres: {
    madre: 'Rosa',
    padre: 'Manolo'
  },
  tieneGato: true
}
```
`alicia` es un objeto que tiene la propiedad `nombre` con un valor asociado a ella, la cadena de texto 'Alicia'. Tiene otra propiedad 'edad' con el número `30` asociada a ella. Las propiedades pueden estar asociadas a datos primitivos (strings, números, booleanos...) o a otros objetos. 

#### Acceder a un elemento de un objeto

Para acceder al valor asociado a una propiedad de un objeto usamos *dot syntax*.  
```javascript
console.log(alicia.edad); // imprime en consola 30
console.log(alicia.colorFavorito); // imprime en consola 'turquesa'
```
#### Modificar o añadir una propiedad de un objeto

```javascript
alicia.edad = 31;
alicia.tieneAmigos = true;
```

### Práctica 14
Define un objeto o varios con distintas propiedades tales como posX, posY, diámetro, lado, etc. y accede a ellas para dibujar formas en el lienzo.   
[Ejemplo](https://pingaprogramadoras.github.io/introP5/practica14/index.html)
[Código](https://github.com/pingaprogramadoras/introP5/tree/master/docs/practica14)