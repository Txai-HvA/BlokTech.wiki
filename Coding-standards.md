Ik heb naar [Clean Code Javascript](https://github.com/ryanmcdermott/clean-code-javascript) gekeken en een aantal van deze principes overgenomen. Verder heb ik gebruik gemaakt van een linter, die fouten opspoort zoals error, bugs, dode code en een formatter om de code netjes te maken.

## Use searchable names
Het is belangrijk dat code leesbaar en doorzoekbaar is. Door geen variabelen te noemen die zinvol blijken te zijn om je app te begrijpen, is het lastig voor andere programmeurs je code te snappen. 

Aangezien ik deze user id vaker gebruik en voor sommige onduidelijk is wat het is, heb ik hier een aparte variabel voor gemaakt.

**Voor**

![Voor](https://i.gyazo.com/9564592311278b17c36360ce9a0c3bef.png)

**Na**

![Na](https://i.gyazo.com/3cb3ccf2bce4cdd69cb22d86184253ec.png)

## Remove dead code

Dode code is net zo slecht als dubbele code. Er is geen reden om het in je codebase te houden. Als je het later weer wilt gebruiken, kan je ook terug gaan in je versie geschiedenis of het ergens anders opschrijven.

Dit stukje code werd niet meer gebruikt, omdat de .env file op een andere manier wordt opgeroepen

![Voor](https://i.gyazo.com/c607d36ab1edee676bad267027d47f95.png)

![Na](https://i.gyazo.com/b71cd726cbb90a73cb0b0dcb1d3989d1.png)

## Only comment things that have business logic complexity

Comments zijn geen vereiste. Goede code documenteert zichzelf meestal. Ik heb comments verwijderd, waarbij de code zichzelf uitlegde en er geen comments nodig waren.

**Voor**

![Voor](https://i.gyazo.com/31e83ae0bd6184d940035cb4d95ab23a.png)

**Na**

![Na](https://i.gyazo.com/20eaeaef0e8298f420f2aab87937ae4d.png)