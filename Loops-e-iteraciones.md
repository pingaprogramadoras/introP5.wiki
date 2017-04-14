## while ... loop
Igual que con `if ... else`, un while loop necesita una expresión booleana que evalúe como verdadera para poder ejecutar las instrucciones contenidas en el bloque de código entre las llaves. La diferencia es que las instrucciones continúan ejecutándose hasta que la expresión booleana evalúa como falsa. Hay que tener cuidado de no entrar en bucles infinitos!

```javascript
var x = 0;
while (x < 10) {
  console.log(x);
  x++;
}
```

### Práctica 15
Define un objeto o varios con distintas propiedades tales como posX, posY, diámetro, lado, etc. y accede a ellas para dibujar formas en el lienzo.   
[Ejemplo](https://github.com/pingaprogramadoras/introP5/tree/master/practicas/practica15)


## for ... loop