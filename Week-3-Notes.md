# Javascript in the Browser
This week we're adding Javascript into the mix of front-end technologies -- HTML and CSS -- that we worked with last week. Javascript was invented as a client-side, or browser-based, language, and that's still where it's most used. 

With just HTML and CSS, there's only a limited amount of interactivity available, such as changing the color of a link when a user hovers over it. With Javascript, we have many more tools to respond to user input and make changes to a page once it's loaded. These three technologies each handle different aspects of a page:

* **HTML** - structure and content
* **CSS** - look and feel
* **Javascript** - behavior 

## DOM Manipulation
One of the primary uses of Javascript is to change the HTML of a page once it's been loaded into the browser. When something on a page changes without the page having to reload, that's usually Javascript. For example, if you type into a search box and you see the search results on the page change as you are typing, that's Javascript.

In order to change the contents of a page, Javascript needs to be able to reach into the HTML and access exactly the elements it wants to manipulate. In this context, the elements in HTML are known as the **DOM**, or _Document Object Model_. Essentially, the DOM is just another way of thinking of the structure of a web page, and it's the standard Javascript uses in order to interact with HTML.

> A Web page is a document. This document can be either displayed in the browser window, or as the HTML source. But it is the same document in both cases. The Document Object Model (DOM) provides another way to represent, store and manipulate that same document. The DOM is a fully object-oriented representation of the web page, and it can be modified with a scripting language such as JavaScript. 

_from [Mozilla Developers Network's Introduction to DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)_

<!-- ### DOM Manipulation and Event Listeners -->

**Read:** 
* [Intro to DOM manipulation and events](https://github.com/lmccart/p5.js/wiki/Intro-to-DOM-manipulation-and-events) in javascript

**Examples on jsfiddle.net**

Along with the code in this repo, I've put a few examples on [jsfiddle.net](http://jsfiddle.net) so you can play around with them live.
- Accessing the DOM [jsfiddle]( http://jsfiddle.net/rover/9d4t2vc7/) | [github](https://github.com/robynitp/networkedmedia/blob/master/5-dom/dom_basics.html)
- Dynamically create DOM elements [jsfiddle](  http://jsfiddle.net/rover/5pw0bumx/) | [github](https://github.com/robynitp/networkedmedia/blob/master/5-dom/create_dom_dynamic.html)
- Mouse listener [jsfiddle]( http://jsfiddle.net/rover/h89f5c8d/) | [github](https://github.com/robynitp/networkedmedia/blob/master/6-listeners/mouse_listener.html)
- Keyboard listener [jsfiddle]( http://jsfiddle.net/rover/3jK9h/) | [github](https://github.com/robynitp/networkedmedia/blob/master/6-listeners/keyboard_listener.html) (*Note: uses a [switch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch)*)
- Button listener [jsfiddle]( http://jsfiddle.net/rover/hakz7hw5/) | [github](https://github.com/robynitp/networkedmedia/blob/master/6-listeners/button_listener.html)
- Add DOM elements with a button [jsfiddle]( http://jsfiddle.net/rover/rj9s62yw/)

For a walk-through of how to use jsFiddle, see the [official tutorial](http://doc.jsfiddle.net/tutorial.html). Note that the tutorial uses the MooTools library, which you won't need for my examples.

####Listeners
Here's a list of all [Javascript Events](https://developer.mozilla.org/en-US/docs/Web/Events). These are the possible options in the `addEventListener()` function. For example, in this code:

```javascript
document.addEventListener('mouseup',doSomething);
```
Some common events are `keyup`, `click`, `drag`, `focus`, `blur`. 

<!--
#####More examples
https://github.com/lmccart/itp-networked-media/tree/master/week3
-->

#### A note on Javascript function syntax
Javascript has a rather unique way of dealing with functions compared to other programming languages. You can add function definitions within other function definitions. The syntax can be very confusing at first. You'll encounter a variety of different approaches when you research how to make things work in Javascript. Let's attempt to demystify a bit.

**Named Functions**

You're familiar already with defining a function and giving it a name, as in this code:

```javascript
function doSomething(){
    console.log("something!");
}
```
In the event listener examples above, we passed the name of a function into another function as a parameter, as in:

```javascript
document.addEventListener('click',doSomething);
```
**Anonymous Functions**

Javascript also lets you write the function itself right into a function call, without giving it a name. That's called an _anonymous function_ and looks like this:

```javascript
document.addEventListener('click',function(){
    console.log("something!");
});
```
Why do this? Let's say the only thing you ever need the function `doSomething()` for is to respond to the click event. Since you only need it in that one place, javascript lets you skip the step of defining and naming it. It also means that you can see what the function does right there in the code, instead of having to search through the script and find the `doSomething` function. Some people find that easier to read. Others disagree. Whichever you choose to use personally, it's good to be able to understand both approaches.

#### Another DOM option: jQuery
If you find that your project needs a lot of fine-tuned DOM control, you might try using the [jQuery library](http://jquery.com). jQuery makes it easy to access DOM elements using CSS syntax, and add event listeners to them. Start with this [jQuery introduction](http://learn.jquery.com/about-jquery/how-jquery-works/) to get a sense of how it works.