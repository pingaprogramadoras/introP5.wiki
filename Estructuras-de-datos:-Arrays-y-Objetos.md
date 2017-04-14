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

Podemos acceder a los elementos de un array a través de su índice. **El índice del primer elemento es el 0.**   
```javascript
var edades = [18, 35, 7, 47, 39];
console.log(edades[0]) // imprime en consola 18
console.log(edades[2]) // imprime en consola 7
```
En programación es muy habitual empezar a contar en `0`. Por lo tanto, si quiero por ejemplo el **quinto** elemento de un array, tengo que pedirle el elemento con índice **4**. 


You can place or access items in the array by index, the first item in an array has index 0.

```javascript
var arr = [];
arr[0] = "moss";
arr[1] = "sludge";
arr[2] = "mold";
console.log(arr); // ["moss", "sludge", "mold"]
console.log(arr[1]); // "sludge"
```

You can use a for loop to iterate over an array.

```javascript
var arr = ["mushrooms", "cheerios", "sparkling water"];
for (var i=0; i<3; i++) {
  arr[i] = "I love "+arr[i];
}
console.log(arr); // ["I love mushrooms", "I love cheerios", "I love sparking water"]
```

Like strings, arrays have some built-in convenience properties and methods. You can see them all in the [MDN array reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#Methods), a few of the common ones follow.

**length**

Gives the length (number of items) of the array. This can be useful for iterating over arrays.

```javascript
var arr = [3, 5, 19];
for (var i=0; i<arr.length; i++) {
  arr[i] *= 2;
}
console.log(arr.length); // 3
console.log(arr); // [6, 10, 38]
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





