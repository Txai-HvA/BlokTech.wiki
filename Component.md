Voor de filter feature heb ik een toggle functie gemaakt in Javascript, die het filter menu toont/verbergt. In deze animatie komt het filter menu van rechts naar links het beeld in.

```javascript
let filterButton = document.querySelector("#filterButton");
let filterMenu = document.querySelector("#filterMenu");
let filterDoneButton = document.querySelector("#filterDoneButton");

//Shows/Hides Filter menu
function toggleFilterMenu() {
    filterMenu.classList.toggle("showFilterMenu");
    filterMenu.scrollIntoView({ behavior: "smooth" });
}

filterButton.addEventListener("click", toggleFilterMenu);
filterDoneButton.addEventListener("click", toggleFilterMenu);
```

Hoe het eruit ziet:

![JS Screenshots](https://i.imgur.com/M3Wd2JD.gif)