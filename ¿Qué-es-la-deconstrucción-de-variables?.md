# Deconstrucción o desesctructuración: qué es

La sintaxis de desestructuración es una expresión de JavaScript que permite extraer valores de arrays o propiedades de objetos en distintas variables.

Esta herramienta puede usarse de varias formas distintas

# Intercambiar valores de variables

Imaginemos que tenemos dos variables y queremos en cierto momento intercambiar sus valores 

La siguiente sintaxis no funcionaría, ya que al asignar el valor de divisaDestino a divisaOrigen, el valor EUR ha quedado sobrescrito.

```javascript
let divisaOrigen = 'EUR';
let divisaDestino = 'GBP';

divisaOrigen = divisaDestino;

console.log(`Convertir de ${divisaOrigen} a ${divisaDestino}`);
//Output: "Convertir de GBP a GBP"
```

Antiguamente este problema podía solventarse utilizando variables temporales, pero las versiones más modernas de javascript nos dan una herramienta adicional. Solo debemos realizar una asignación múltiple envolviendo los nombres de las variables entre corchetes [].

```javascript
let divisaOrigen = 'EUR';
let divisaDestino = 'GBP';

[divisaOrigen, divisaDestino] = [divisaDestino, divisaOrigen];

console.log(`Convertir de ${divisaOrigen} a ${divisaDestino}`);
//Output: "Convertir de GBP a EUR"
```

# Destructuración de arrays

La destructuración de arrays nos permite tomar elementos del array y asignarlos a distintas variables, de forma eficiente en una línea de código.

La sintáxis consiste en declarar una serie de variables envueltas en brackets [] e igualarlas al array.
```javascript
const order = ['first', 'second','third'];

const [one, two, three] = order;

console.log(one);
console.log(two);
console.log(three);

// Output:
"first"
"second"
"third"
```

¿Pero qué ocurre si la longitud del array es inferior o superior al número de variables proporcionado?

Si la longitud es inferior, las variables adicionales tendrán valor undefined:
```javascript
const order = ['first', 'second','third'];

const [one, two, three, four] = order;

console.log(one);
console.log(two);
console.log(three);
console.log(four);

// Output:
"first"
"second"
"third"
undefined
```

Si la longitud es superior, los elementos del array adicionales simplemente no serán asignados.

```javascript
const order = ['first', 'second','third', 'fourth'];

const [one, two, three] = order;

console.log(one);
console.log(two);
console.log(three);

// Outuput:
"first"
"second"
"third"
```

# Destructuración de objetos

La sintaxis básica es muy similar a la destructuración de arrays, pero debemos envolver los nombres de las variables entre llaves {}, y estos deberán coincidir con los nombres del atributo del objeto.

```javascript
const user = {
  name: 'Mimi',
  email: 'mimi@miau.com'
};

const {name, email} = user;

console.log(name);
console.log(email);

// Output:
"Mimi"
"mimi@miau.com"
```

Si los nombres de las variables no coinciden con los atributos del objeto, obtendremos undefined:

```javascript
const user = {
  name: 'Mimi',
  email: 'mimi@miau.com'
};

const {nombre, email} = user;

console.log(nombre);
console.log(email);

// Output:
undefined
"mimi@miau.com"
```

# Utilizar objetos como argumentos de funciones mediante destructuración

Al definir una función, podemos establecer como argumento las propiedades de un objeto mediante la técnica de destructuración del apartado anterior.

Así, tendremos acceso a las propiedades del objeto para poder utilizarlas en la función. Una vez más, los nombres de los argumentos deberán coincidir con las keys del objeto.

```javascript
const user = {
  name: 'Mimi',
  email: 'mimi@miau.com'
};

const userData = ({name, email}) => {
  console.log(`${name}'s email address is: ${email}`);
}

userData(user);
// Output: "Mimi's email address is: mimi@miau.com"
```

# Fuentes:

* Guías Devcamp
* https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment
* https://lenguajejs.com/javascript/arrays/desestructuracion-arrays/

