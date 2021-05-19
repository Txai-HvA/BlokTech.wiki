Het standaard gedrag van JavaScript om declaraties naar boven te verplaatsen wordt **hoisting** genoemd. In JavaScript kan een variabele worden gebruikt voordat deze is gedeclareerd (W3Schools, 2021).

```javascript
x = 10; //Geef x de waarde van 10

elem = document.getElementById("demo"); 
elem.innerHTML = x;

var x; // Declareer x 
```

```javascript
var x; // Declareer x 
x = 10; //Geef x de waarde van 10

elem = document.getElementById("demo"); 
elem.innerHTML = x;
```

Deze 2 stukken code geven exact hetzelfde resultaat.

## let & const

Het gebruik van een let variabel voordat deze wordt gedeclareerd, zal resulteren in een ReferenceError (W3Schools, 2021).

```javascript
genre = "Pop";
let genre;
```

Het gebruik van een const variabel voordat deze wordt gedeclareerd, geeft een syntax error, dus de code zal niet worden uitgevoerd (W3Schools, 2021).

```javascript
genre = "Pop";
const genre;
```

### let & const in mijn app

Deze code werkt wel.

![Code die werkt](https://i.gyazo.com/45f03264181fb502afba061832ace516.png)

Deze code werkt niet.

![Code die niet werkt](https://i.gyazo.com/9faaa304c863745f63e8f047d36154e0.png)

![ReferenceError](https://i.gyazo.com/a80059cc81856a98385e65f6ffabdf23.png)



## Bronnen
- JavaScript Hoisting. (z.d.). W3Schools. Geraadpleegd op 15 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp