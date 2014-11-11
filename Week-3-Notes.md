---
**Announcement** _This week's reading response assignment has changed, as of 11/11/14. We'll be reading the Jer Thorpe article this week, which was originally on the syllabus for next week. See [week 3 on the syllabus](https://github.com/robynitp/networkedmedia/wiki#week-3-html-meets-javascript-the-dom) for full details._

---
## DOM Manipulation and Event Listeners

**Read:** 
* [Intro to DOM manipulation and events](https://github.com/lmccart/p5.js/wiki/Intro-to-DOM-manipulation-and-events) in generic javascript
* [Beyond the Canvas](https://github.com/lmccart/p5.js/wiki/Beyond-the-canvas) - using the p5.dom library

**Examples on jsfiddle.net**

Along with the code in this repo, I've put a few examples on [jsfiddle.net](http://jsfiddle.net) so you can play around with them live.
- [Accessing the DOM]( http://jsfiddle.net/rover/9d4t2vc7/) 
- [Dynamically create DOM elements](  http://jsfiddle.net/rover/5pw0bumx/)
- [Mouse listener]( http://jsfiddle.net/rover/h89f5c8d/)
- [Keyboard listener]( http://jsfiddle.net/rover/3jK9h/) (*uses a [switch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch)*)
- [Button listener]( http://jsfiddle.net/rover/hakz7hw5/)
- [Add DOM elements with a button]( http://jsfiddle.net/rover/rj9s62yw/)

*p5.dom*
- [P5 DOM with Canvas](http://jsfiddle.net/rover/0r7ydo1s/) (*This is possible in jsfiddle by using the [hosted versions](http://cdnjs.com/libraries/p5.js) of p5.js and p5.dom.js in the "External Resources" area on the right sidebar in jsfiddle*)

For a walk-through of how to use jsFiddle, see the [official tutorial](http://doc.jsfiddle.net/tutorial.html). Note that the tutorial uses the MooTools library, which you won't need for my examples.

####Listeners
In plain Javascript (not P5), here's a list [Javascript Events](https://developer.mozilla.org/en-US/docs/Web/Events). These are the possible options in the `addEventListener()` function. For example, in this code:

    document.addEventListener('mouseup',doSomething);

Some common events are `keyup`, `click`, `drag`, `focus`, `blur`. 

In p5.js, event listeners are designed to work much like the mouse and keyboard functions you're used to in Processing. There are also Touch events available for mobile applications. Note that these are part of the main p5.js library and not p5.dom.js. See the [list of event functions](http://p5js.org/reference/#group-Input) available in p5.

The documentation for [MouseClicked()](http://p5js.org/reference/#/p5/mouseClicked) in the p5 reference includes an example that's a good place to start.

#####More examples
https://github.com/lmccart/itp-networked-media/tree/master/week3

#### Another DOM option: jQuery
If you find that your project needs a lot of fine-tuned DOM control and you don't need the p5 drawing tools, you might try using the [jQuery library](http://jquery.com) instead of the p5.dom library. (That's not to say you have to use only one -- there may be projects where you make use of both at once.) jQuery makes it easy to access DOM elements using CSS syntax, and add event listeners to them. Start with this [jQuery introduction](http://learn.jquery.com/about-jquery/how-jquery-works/) to get a sense of how it works.
