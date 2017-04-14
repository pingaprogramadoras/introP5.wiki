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
### Acceder a un elemento del array
Podemos acceder a los elementos de un array a través de su índice. **El índice del primer elemento es el 0.** 
```javascript
var edades = [18, 35, 7, 47, 39];
console.log(edades[0]); // imprime en consola 18
console.log(edades[2]); // imprime en consola 7
```
En programación es muy habitual empezar a contar en `0`. Por lo tanto, si quiero por ejemplo el **quinto** elemento de un array, tengo que pedirle el elemento con índice **4**. 

### Modificar \(o añadir\) un elemento del array

Podemos modificar un elemento del array asignándole un valor de la siguiente forma. (Esto nos permite también añadir valores al array, pero existe otro método que vamos a ver a continuación.)
```javascript
var numeros = [1, 2, 3, 4, 5];
numeros[2] = 7;
console.log(numeros); // imprime en consola [ 1, 2, 7, 4, 5 ]
```
El array posee una serie de propiedades y métodos que vienen incorporados y que son muy útiles. 

**length**
Nos da la longitud (número de elementos) del array. 

```javascript
var numeros = [3, 5, 19];
console.log(numeros.length); // 3
```

**push()**

Adds (pushes) a new element to the end of the array, increasing the length of the array by 1.

```javascript
var arr = [30, 10, 0];
arr.push(true);
console.log(arr.length); // 4
console.log(arr); // [30, 10, 0, true]
```

**indexOf(elt)**

Returns the index of given element, or returns -1 if it's not found.

```javascript
var array = [2, 5, 9];
var index = array.indexOf(2); // 0
index = array.indexOf(7); // -1
index = array.indexOf(9, 2); // 2
index = array.indexOf(2, -1); // -1
index = array.indexOf(2, -3); // 0
```


## Objetos





