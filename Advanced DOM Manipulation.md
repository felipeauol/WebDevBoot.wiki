# DOM Events

To add interactivity in websites there are many user actions we can track and create visual responses to:

- clicking a button
- drag and drop
- pressing a certain key

In order to watch for such events we select an item and then attach an `event listener` to that element using the `addEventListener` method:

```javascript
element.addEventListener(type, functionToCall);
```
For example:

```javascript
//select an element
var button = document.querySelector("button");

//add event listener

button.addEventListener("click", function() {
    console.log("Someone clicked the button");
})
```
We can associate an event to a change in the same element or change a different element entirely:

```javascript
button.addEventListener("click", function() {
    paragraph.style.color = "red";
    paragraph.textContent = "The button was clicked";
})
```

- Inside a listener function the keyword `this` refers to the item that is being listened to
- In the following example, we select a group of elements and use a for loop to add listeners to each of them
- `this` refers to the current `<li>` tag in the iteration:

```javascript
var lis = document.querySelectorAll("li");

for( let i = 0; i < lis.legth; i++){
    lis[i].addEventListener("click", function(){
        this.style.color = "purple";
    })        
}
```