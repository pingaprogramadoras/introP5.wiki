## while ... loop
Igual que con `if ... else`, un while loop necesita una expresión booleana que evalúe como verdadera para poder ejecutar las instrucciones contenidas en el bloque de código entre las llaves. La diferencia es que las instrucciones continúan ejecutándose hasta que la expresión booleana evalúa como falsa. Hay que tener cuidado de no entrar en bucles infinitos!

```javascript
var x = 0;
while (x < 10) {
  console.log(x);
  x++;
}
```

### Práctica 14


## for ... loop