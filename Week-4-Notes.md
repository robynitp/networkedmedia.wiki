## Using p5.js
[p5.js](http://p5js.org/) is a Javascript library that lets you use the functionality of Processing in a Javascript context. Much of what you already know how to do in Processing, you'll be able to do seamlessly in p5.js. Developed at ITP by Lauren McCarthy and others, p5.js shares Processing's philosophy of making programming accessible to students, artists, and makers.

In order to use p5 in your project, you just need to include the p5.js javascript file in your HMTL, the same way you would any other Javascript file. (That's what the term "Javascript library" means, by the way -- a script written by someone else that you bring into your project and use.)

#### Set up p5.js
Follow the steps in [Getting started with p5.js](http://p5js.org/get-started/).

Your p5 project will have 3 files:

1. *p5.js* -- the p5 library file you downloaded from http://p5js.org/download/ 
2. *sketch.js* -- your custom javascript file (call it whatever you like)
3. *index.html* -- HTML file that references your 2 javascript files (doesn't have to be named "index")

For reference, start with these example p5 projects in this repo:

* Skeleton files; useful as a template when starting a new project:
     https://github.com/robynitp/networkedmedia/tree/master/week4/01-p5js/01-empty_example  
* Creates a few simple shapes:
     https://github.com/robynitp/networkedmedia/tree/master/week4/01-p5js/02-simple_example 

For an additional walk-through of how p5.js works, see the [p5.js overview](https://github.com/processing/p5.js/wiki/p5.js-overview).

**A note about Canvas**

P5.js takes advantage of the HTML5 element `<canvas>` to render to the browser the type of visual content that we're used to in Processing. Canvas exists independently of p5, and has its own set of Javascript methods that can be used directly. Behind the scenes, p5.js creates a `<canvas>` element in the browser and draws on it. If you use the element inspector in Dev Tools with your p5 project, you'll see that the HTML element `<canvas>` shows up in your `<body>` tag even though you didn't write it in your HTML file. You may not ever need to interact with the canvas element directly in your p5.js projects, but it's worth knowing that it's there.

_FYI:_
* Differences between p5.js and Processing: [Processing - p5.js transition](https://github.com/lmccart/p5.js/wiki/Processing-transition)
* The HTML5 Canvas element without p5: [HTML5 Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)

##### Next steps
See the [p5.js Reference](http://p5js.org/reference/) for a list of methods available. You'll notice the similarities to Processing; many of the drawing methods -- like `rect()`, `line()`, `ellipse()`, etc -- are exactly the same. The [mouse and keyboard methods](http://p5js.org/reference/#group-Input) are also very similar, and are a good place to start. Take a look at the many [examples and demos](http://p5js.org/learn/#examples) for more ideas.

## p5.js and the DOM
You can use p5.js with the canvas element while at the same time interacting with DOM elements as we did in plain Javascript last week. However, p5 also has a library especially designed for manipulating the DOM with p5. You don't *have* to use it -- regular Javascript will still work just fine -- but you might find that it simplifies some of Javascript's lengthy functions. For an intro to the **[p5 DOM library](http://p5js.org/reference/#/libraries/p5.dom)**, see [Beyond the Canvas](https://github.com/lmccart/p5.js/wiki/Beyond-the-canvas).

**Example** using p5.js with p5.dom:  [jsfiddle](http://jsfiddle.net/rover/0r7ydo1s/) | [github](https://github.com/robynitp/networkedmedia/tree/master/week4/02-p5_dom/14a_canvas_p5_dom) (*This is possible in jsfiddle by using the [hosted versions](http://cdnjs.com/libraries/p5.js) of p5.js and p5.dom.js in the "External Resources" area on the left sidebar in jsfiddle*)

---

### Another DOM option: jQuery (not required)
If you find that your project needs a lot of fine-tuned DOM control and you don't need the p5 drawing tools, you might try using the [jQuery library](http://jquery.com) instead of the p5.dom library. jQuery makes it easy to access DOM elements using CSS syntax, and add event listeners to them. It also provides some nifty [visual effects](http://api.jquery.com/category/effects/). Start with this [jQuery introduction](http://learn.jquery.com/about-jquery/how-jquery-works/) to get a sense of how it works.