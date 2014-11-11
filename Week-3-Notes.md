**Read:** 
* [Intro to DOM manipulation and events](https://github.com/lmccart/p5.js/wiki/Intro-to-DOM-manipulation-and-events)
* [Beyond the Canvas: p5 dom library](https://github.com/lmccart/p5.js/wiki/Beyond-the-canvas)

**Examples on jsfiddle.net**

Along with the code in this repo, I've put a few examples on [jsfiddle.net](http://jsfiddle.net) so you can play around with them live.
- Accessing the DOM: http://jsfiddle.net/rover/9d4t2vc7/ 
- Dynamically create dom elements:  http://jsfiddle.net/rover/5pw0bumx/
- Mouse listener: http://jsfiddle.net/rover/h89f5c8d/
- Keyboard listener: http://jsfiddle.net/rover/3jK9h/
- Button listener: http://jsfiddle.net/rover/hakz7hw5/

For a walk-through of how to use jsFiddle, see the [official tutorial](http://doc.jsfiddle.net/tutorial.html). Note that the tutorial uses the MooTools library, whereas my examples use plain javascript, with no external library.

#####Listeners
In plain Javascript (not P5), here's a list [Javascript Events](https://developer.mozilla.org/en-US/docs/Web/Events). These are the possible options in the `addEventListener()` function. For example, in this code:

    document.addEventListener('mouseup',doSomething);

