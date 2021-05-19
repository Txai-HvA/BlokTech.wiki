## Context vs. Scope

Context en scope zijn niet hetzelfde. 

Elke functie aanroep heeft een scope een een context die eraan is gekoppeld. Scope is **function-based** en context is **object-based**. Scope heeft betrekking op de variable toegang van een functie wanneer deze wordt aangeroepen en is uniek voor elke aanroep. Context is altijd de waarde van het trefwoord **this**, wat een verwijzing is naar het object dat de momenteel uitgevoerde code "bezit" (Ryan Morr., 2013). 


## this

Context wordt meestal bepaald door hoe een functie wordt aangeroepen. Wanneer een functie wordt aangeroepen als een methode van een object, wordt dit ingesteld op het object waarop de methode wordt aangeroepen (Ryan Morr., 2013). 

```javascript
var obj = {
    foo: function() {
        return this;   
    }
};
obj.foo() === obj; // true
```

Hetzelfde principe is van toepassing bij het aanroepen van een functie met de nieuwe operator om een instance van een object te maken (Ryan Morr., 2013). 

```javascript
function foo() {
    alert(this);
}

foo() // window
new foo() // foo
```

## Bronnen 

- Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Understanding Scope and Context in JavaScript. http://ryanmorr.com/understanding-scope-and-context-in-javascript/