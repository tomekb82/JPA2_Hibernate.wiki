### JS/AngularJS

- hoisting - is JavaScript's default behavior of moving declarations to the top.

Initializations are Not Hoisted

Let's summarise what we've learned so far:

    While using es5 var, trying to use undeclared variables will lead to the variable being assigned a value of undefined upon hoisting.
    While using es6 let and const, using undeclared variables will lead to a Reference Error because the variable remains uninitialised at execution.

Therefore,

    We should make it a habit to declare and initialise JavaScript variables before use.
    Using strict mode in JavaScript es5 can help expose undeclared variables.


funkcje

```
// Function declarations
hoisted(); // Output: "This function has been hoisted."

function hoisted() {
  console.log('This function has been hoisted.');
};

//Function expressions, however are not hoisted.
expression(); //Output: "TypeError: expression is not a function

var expression = function() {
  console.log('Will this work?');
};

```
- apply(tab[]), call(a1,o2,...)

- wartosc boolean dla string to true

```
var a ="text" && 1; //true

var b = "text";
var c = !!b; // false
```

- "::" - one way data binding

- wywmuszenie cyklu digest:

applyAsync(), $timeout

- Object.create() - kopiowanie prototypu z obiektów (nie uruchamia konstruktora w odróznienia od operatora new Object())

method creates a new object with the specified prototype object and properties.

```
Dog.prototype = Object.create(Animal.prototype)
```

- Object.assign() 

kopiuje wszystkie ważne, przeliczalne właściwości z jednego lub więcej obiektów źródłowych do obiektu docelowego. Zwraca obiekt docelowy.


- kiedy nie można użyć lambdy (=>)

w konstruktorach, w metodzie obiektu

### JAVA

- transakcje

jezeli damy regired_new na metodzie a na beanie damy required, to nie tworzymy nowej transakcji,
bo kontekst springa widzi tylko adnotacje na poziomie beana

- wstrzykiwanie zależności

przez settery

przez konstruktor: przydatne w testach, możliwość wywołania zdalnego beanów, ale problem z cyklami