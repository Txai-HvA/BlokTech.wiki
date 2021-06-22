Ik heb naar [Clean Code Javascript](https://github.com/ryanmcdermott/clean-code-javascript) gekeken en een aantal van deze principes overgenomen. Verder heb ik gebruik gemaakt van een linter, die fouten opspoort zoals error, bugs, dode code en een formatter om de code netjes te maken.

## Use searchable names
Het is belangrijk dat code leesbaar en doorzoekbaar is. Door geen variabelen te noemen die zinvol blijken te zijn om je app te begrijpen, is het lastig voor andere programmeurs je code te snappen. 

Aangezien ik deze user id vaker gebruik en voor sommige onduidelijk is wat het is, heb ik hier een aparte variabel voor gemaakt.

**Voor**

![Voor](https://i.gyazo.com/9564592311278b17c36360ce9a0c3bef.png)

**Na**

![Na](https://i.gyazo.com/3cb3ccf2bce4cdd69cb22d86184253ec.png)

## Remove dead code

Dode code is net zo slecht als dubbele code. Er is geen reden om het in je codebase te houden. Als je het later weer wilt gebruiken, kan je ook terug gaan in je versie geschiedenis of het ergens anders opschrijven. Aangezien ik **const result** niet opnieuw gebruikte, had ik deze verwijderd.

![Voor](https://i.gyazo.com/fd2f67107dadc41158a88c22a95edd74.png)

**Na**

![Na](https://i.gyazo.com/e03c7878995131a60f203a6739c973d4.png)

## Only comment things that have business logic complexity

Comments zijn geen vereiste. Goede code documenteert zichzelf meestal. Ik heb comments verwijderd, waarbij de code zichzelf uitlegde en er geen comments nodig waren.

**Voor**

![Voor](https://i.gyazo.com/31e83ae0bd6184d940035cb4d95ab23a.png)

![Voor](https://i.gyazo.com/b293ca4a4629fa348be2590b7ca6ec4e.png)

**Na**

![Na](https://i.gyazo.com/20eaeaef0e8298f420f2aab87937ae4d.png)

![Na](https://i.gyazo.com/4fbfee4569f1465e9471a2afe9971d0f.png)

## Avoid positional markers

Ik wilde bepaalde stukken code van elkaar scheiden, maar dit zorgde eigenlijk alleen maar voor dat het er rommelig uit zag.

**Voor**

![Voor](https://i.gyazo.com/9cf3a1b955b696b455bdfb6af597c30e.png)

**Na**

![Na](https://i.gyazo.com/d7a6e83a9b9eb28e2ce5ab7004e45041.png)

## Don't leave commented out code in your codebase

Code die gecomment is die je niet meer gaat gebruiken, kan je net zo goed weg halen. Het blijft altijd bewaard in je versie geschiedenis.
Aangezien ik nu een database gebruik, is het niet meer nodig deze gecommente code te behouden.

**Voor**

![Voor](https://i.gyazo.com/6d639e0d89758fc92d08e70bb016ee73.png)

**Na**

![Na](https://i.gyazo.com/f6f7ba5a2e84c4e7a592b883ca7f1fa5.png)

## Overig

Tenslotte heb ik met eslint ingesteld dat:
- Semicoloms verwijderd worden
- Er wordt altijd met 4 spaties ingesprongen
- Alleen enkel quotes mogen worden gebruikt
- Variabelen die niet worden gebruikt geven een error

![Eslint config](https://i.gyazo.com/132020f439f673142779ba2557ecb4e9.png)
