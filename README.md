En programación, los operadores son símbolos que nos permiten hacer operaciones con variables y valores. Los más comunes son:

Operadores aritméticos

Operadores de asignación

Operadores lógicos

Operadores aritmeticos:
| Operador | Significado      | Ejemplo | Resultado |
| -------- | ---------------- | ------- | --------- |
| `+`      | Suma             | 5 + 3   | 8         |
| `-`      | Resta            | 5 - 3   | 2         |
| `*`      | Multiplicación   | 5 * 3   | 15        |
| `/`      | División         | 6 / 3   | 2         |
| `%`      | Módulo (residuo) | 5 % 2   | 1         |
Ejemplo:
let a = 10;
let b = 3;

console.log(a + b); // 13
console.log(a % b); // 1

Operadores de assignación:
| Operador | Significado         | Ejemplo |
| -------- | ------------------- | ------- |
| `=`      | Asigna un valor     | x = 5   |
| `+=`     | Suma y asigna       | x += 3  |
| `-=`     | Resta y asigna      | x -= 2  |
| `*=`     | Multiplica y asigna | x *= 2  |
| `/=`     | Divide y asigna     | x /= 2  |
Ejemplo:
let x = 5;
x += 3; // Ahora x vale 8
x *= 2; // Ahora x vale 16

Operadores Lógicos:
| Operador | Significado    | Ejemplo       | Resultado |      |   |       |      |
| -------- | -------------- | ------------- | --------- | ---- | - | ----- | ---- |
| `&&`     | AND (Y)        | true && false | false     |      |   |       |      |
| `        |                | `             | OR (O)    | true |   | false | true |
| `!`      | NOT (Negación) | !true         | false     |      |   |       |      |
Ejemplo:
let edad = 18;
let tieneID = true;

if (edad >= 18 && tieneID) {
  console.log("Puede entrar");
}
