# What is jQuery

jQuery is a DOM manipulation library and the most popular JavaScript library in use. 
A JavaScript library is file containing a collection of methods that can be added to a project.
jQuery simplifies processes such as:

- Selecting and Manipulating elements
- Adding styles
- Adding event listeners
- Animate and add effects to elements 
- Make HTTP requests (AJAX)

# Why use jQuery

- Simplifies the use of the DOM API
- Make code briefer and clearer
- Handles cross-browser support
- Ajax
- Large community

# Why not use jQuery

- DOM API has been updated since jQuery conception
- There are always alternatives that do not use jQuery
- Performance

# jQuery Selectors

In jQuery elements are selected using `$("selector")`, where css style selectors are used:

```javascript
$("img")
$(".selected")
$("#mode")
```

*Styles* can be manipulated by using the `.css(property, value)` scheme after selecting an element

```javascript
$(".selected").css("color", "red");
```

You can also pass an object containing styles to simplify style application via jQuery:

```javascript
var styles = {
    color: red
    background: blue;
    border: 2px solid red;
}

$(".selected").css(styles);
``` 
Multiple elements can be styles at the once by using `.css()` on the object containg all elements:

```javascript
var styles = {
    color: red
    background: blue;
    border: 2px solid red;
}

$("li").css(styles)
``` 
# Other Common jQuery Selectors

### val()
    Gets the value of the first element from the object provided or sets the value of all elements selected

### text()
    Can be used to retrieve the text content from an element including its descendants. Can also be used to set the text value of these elements.

```javascript
//return the text within h1
$("h1").text();

//set text of h1
$("h1").text("New Title");

//set text of all li selected
$("li").text("item")
```
### attr()
    Gets the value of an attribute for the first element from the object provided or sets an attribute for all elements provided

```javascript
//return the 'source' attribute of the first selected image
$('img').attr("src")                                       

//set the 'src' of all images to the string provided
$('img').attr("src", "https://i.imgur.com/2c8AeGQ.jpg")     
```
### html()
    Gets the HTML content of the first element in the object provided or sets the HTML content of a given obejct

```javascript
//return the HTML from ul tag
    $("ul").html()

//set the HTML of an element
    $("ul").html(<li>One</li><li>Two</li>)
```

## Manipulating Classes
    There are three common methods to change classes in jQuery:

- addClass()
- removeClass()
- toggleClass()

They all behave like the respective DOM API methods and can be used on a single selected element or on a collection of elements.

# jQuery Events

###click()
Adds a listener for a click event to an element of collection of elements

```javascript
$("button").click(function(){
    console.log("The button was clicked");
})
```
In jQuery, `this` can also be used to refer to the element being listened to by using `$(this)`

```javascript
$("button").click(function(){
    //print the text within the clicked element
    console.log($(this).text());
})
```

###keypress()
Adds a listener for a keyboard key press to an element or collection of elements

```javascript
$("input[type=text]").keypress(function(){
    console.log("A key was pressed");
})
```

We can also determine which key was pressed by inspecting the `event` object generated after the key press

```javascript
$("input[type=text]").keypress(function(event){
    //determine if the key code is 13 (Enter)
    if(event.which === 13){
        console.log("Enter was pressed");
    }
})
```

##on()
Analogous to `addEventListener` in which it can be used with all other event type

```javascript
$("button").on("click",function(){
    console.log("Someone clicked the button");
})
```

-> `click()` only adds listeners for existing elements while `on()` will add listeners for all potential future elements

#jQuery Effects
`fadeOut()`, `fadeIn()` and `fadeToggle()` control fade effects and provide the option to include a callback function to execute actions after the effect is completed

```javascript
$("button").on("click", function(){
    $("div").fadeIn(2000, function(){
        console.log("Effect is finished");
    })
})
```
`slideUp()`, `slideDown()` and `slideToggle()` are analogous to fade effects and also have an optional callback function.


----
- Event binding on dynamically created elements

```javascript
$(staticAncestors).on(eventName, dynamicChild, function() {});
```

