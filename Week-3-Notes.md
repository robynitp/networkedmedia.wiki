---
**Announcement** _This week's reading response assignment has changed, as of 11/11/14. We'll be reading the Jer Thorpe article this week, which was originally on the syllabus for next week. See [week 3 on the syllabus](https://github.com/robynitp/networkedmedia/wiki#week-3-html-meets-javascript-the-dom) for full details._

---
## DOM Manipulation and Event Listeners

**Read:** 
* [Intro to DOM manipulation and events](https://github.com/lmccart/p5.js/wiki/Intro-to-DOM-manipulation-and-events) in generic javascript
* [Beyond the Canvas](https://github.com/lmccart/p5.js/wiki/Beyond-the-canvas) - using the p5.dom library

**Examples on jsfiddle.net**

Along with the code in this repo, I've put a few examples on [jsfiddle.net](http://jsfiddle.net) so you can play around with them live.
- Accessing the DOM [jsfiddle]( http://jsfiddle.net/rover/9d4t2vc7/) | [github](https://github.com/robynitp/networkedmedia/blob/master/5-dom/dom_basics.html)
- Dynamically create DOM elements [jsfiddle](  http://jsfiddle.net/rover/5pw0bumx/) | [github](https://github.com/robynitp/networkedmedia/blob/master/5-dom/create_dom_dynamic.html)
- Mouse listener [jsfiddle]( http://jsfiddle.net/rover/h89f5c8d/) | [github](https://github.com/robynitp/networkedmedia/blob/master/6-listeners/mouse_listener.html)
- Keyboard listener [jsfiddle]( http://jsfiddle.net/rover/3jK9h/) | [github](https://github.com/robynitp/networkedmedia/blob/master/6-listeners/keyboard_listener.html) (*Note: uses a [switch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch)*)
- Button listener [jsfiddle]( http://jsfiddle.net/rover/hakz7hw5/) | [github](https://github.com/robynitp/networkedmedia/blob/master/6-listeners/button_listener.html)
- Add DOM elements with a button [jsfiddle]( http://jsfiddle.net/rover/rj9s62yw/)

*p5.dom*
- p5.dom with Canvas [jsfiddle](http://jsfiddle.net/rover/0r7ydo1s/) | [github](https://github.com/robynitp/networkedmedia/blob/master/5-dom/p5_dom/14a_canvas_p5_dom/) (*This is possible in jsfiddle by using the [hosted versions](http://cdnjs.com/libraries/p5.js) of p5.js and p5.dom.js in the "External Resources" area on the right sidebar in jsfiddle*)

For a walk-through of how to use jsFiddle, see the [official tutorial](http://doc.jsfiddle.net/tutorial.html). Note that the tutorial uses the MooTools library, which you won't need for my examples.

####Listeners
In plain Javascript (not P5), here's a list [Javascript Events](https://developer.mozilla.org/en-US/docs/Web/Events). These are the possible options in the `addEventListener()` function. For example, in this code:

```javascript
document.addEventListener('mouseup',doSomething);
```
Some common events are `keyup`, `click`, `drag`, `focus`, `blur`. 

In p5.js, event listeners are designed to work much like the mouse and keyboard functions you're used to in Processing. There are also Touch events available for mobile applications. Note that these are part of the main p5.js library and not p5.dom.js. See the [list of event functions](http://p5js.org/reference/#group-Input) available in p5.

The documentation for [MouseClicked()](http://p5js.org/reference/#/p5/mouseClicked) in the p5 reference includes an example that's a good place to start.

#####More examples
https://github.com/lmccart/itp-networked-media/tree/master/week3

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
If you find that your project needs a lot of fine-tuned DOM control and you don't need the p5 drawing tools, you might try using the [jQuery library](http://jquery.com) instead of the p5.dom library. (That's not to say you have to use only one -- there may be projects where you make use of both at once.) jQuery makes it easy to access DOM elements using CSS syntax, and add event listeners to them. Start with this [jQuery introduction](http://learn.jquery.com/about-jquery/how-jquery-works/) to get a sense of how it works.
