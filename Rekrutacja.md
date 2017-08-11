## JS1

event queue : setTimeout(function(){}, 0) - wykona sie po wykonaniu funkcji,

generalnie JS jest jednowatkowy, ale sa clousures ktore ciagna ze soba kontekst

js jest zdarzeniowy

clousures - przekazywanie funkcji(np.do innych funkcji lub ich zwracania przez return) - tworzenie i utrzymywanie clousures, zmienne są 'ciagniete' z wywolaniach

- ES6:let,const - nie mozna ledeklarowac zmiennych ponownie

- czyszczenie tablicy arr.length = 0 lub arr.splice(0,rozmiar_tablicy)

- sprawdzenie czy obiekt jest tablica Array.isArray(x)

przechodzenie po DOM'ie - przechodzimy po CSS od lewej i sprawdzamy jakie są selektory
dlatego selektory długie są niewydajne (patrz BEM - jak pisac wyjane CSSy)

[ngModel] (ngModelChange)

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