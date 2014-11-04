# Javascript & p5.js
In class this week, we talked about the fundamentals of Javascript -- where to put your code, how to run it, and how to debug it in the console with developer tools. We looked at how to access an HTML element -- also known as a *DOM* element -- with Javascript and manipulate it with code. I also introduced P5.org, a javascript library that lets you work with Javascript in much the same way you work with Processing. 

During this week and next week, we'll be working both in "plain" javascript and with the p5.js library. For this week, the production part of the assignment is to build something with p5.js, but the tutorial part of the assignment involves learning about Javascript in general. Don't worry too much about the DOM aspects (the `document.getElementById()` code that I demo'ed in class) this week; we'll re-visit it next time.

---

## Plain ol' Javascript
Start with [Javascript Basics](https://github.com/lmccart/p5.js/wiki/JavaScript-basics) 

Set up an HTML page with Javascript; see examples in the repo: https://github.com/robynitp/networkedmedia/tree/master/3-js

#### Dev Tools and Console
Most modern browsers have Developer Tools which give you access to the Javascript console, where you can debug your Javascript code. We'll demo with Chrome Developer Tools, but similar tools exist in Safari, Firefox, and others.

To open developer tools from the menu bar in Chrome, go to View > Developer > Developer Tools (notice there is also a keyboard shortcut to do this).

![open chrome developer tools](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/week2/openDevTools.png)

When it opens, depending on the page currently open in your browser, you might see something like this:

![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/week2/console_browser_elements.png)

Choose "Console" from the tabs along the top of the Developer Tools panel, and you'll see something like this:

![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/week2/console_detail.png)

**Hello Console**

Create a new HTML file using the code from [this example file](https://github.com/robynitp/networkedmedia/blob/master/3-js/4console/console.html), and open it in two places: (1) in a text editor like Sublime and (2) in Chrome with the Console panel visible. In the console, you'll see some output. In the text editor, look for lines of Javascript where `console.log()` is called to find the places that produced the console output. 

**Further Practice**

Now that you have a few examples of how to produce output with Javascript -- in the browser window using `getElementById` and `innerHTML`, and in the console with Dev Tools -- play around and see what you can create.

(_optional_) For additional exercises and guidance with Javascript fundamentals, try the [Codecademy Javascript interactive tutorials](http://www.codecademy.com/en/tracks/javascript). Or check out [this Javascript 101 Guide](http://learn.jquery.com/javascript-101/).

(_optional_) There are many more things you can do with Developer Tools. They are really handy for working with CSS, for instance. Google has a [free code school module on using Chrome Dev Tools](http://discover-devtools.codeschool.com/). It gets more in depth than we'll need for this class, but check out Chapter 1 for a demo of using Dev Tools for HTML and CSS. Chapters 2 and 3 are helpful too if you want to go further.

---

## p5.js
[p5.js](http://p5js.org/) is a Javascript library that lets you use the functionality of Processing in a Javascript context. Much of what you already know how to do in Processing, you'll be able to do seamlessly in p5.js. Developed at ITP by Lauren McCarthy and others, p5.js shares Processing's philosophy of making programming accessible to students, artists, and makers.

In order to use p5 in your project, you just need to include the p5.js javascript file in your HMTL, the same way you would any other Javascript file. (That's what the term "Javascript library" means, by the way -- a script written by someone else that you bring into your project and use.)

#### Set up p5.js
Follow the steps in [Getting started with p5.js](http://p5js.org/get-started/).

Your p5 project will have 3 files:

1. *p5.js* -- the p5 library file you downloaded from http://p5js.org/download/ 
2. *sketch.js* -- your custom javascript file (call it whatever you like)
3. *index.html* -- HTML file that references your 2 javascript files (doesn't have to be named "index")

For reference, see the example p5 projects in this repo:

* Skeleton files; useful as a template when starting a new project:
     https://github.com/robynitp/networkedmedia/tree/master/4-p5js/empty_example  
* Creates a few simple shapes:
     https://github.com/robynitp/networkedmedia/tree/master/4-p5js/simple_example 

**A note about Canvas**

P5.js takes advantage of the HTML5 element `<canvas>` to render to the browser the type of visual content that we're used to in Processing. Canvas exists independently of p5, and has its own set of Javascript methods that can be used directly. Behind the scenes, p5.js creates a `<canvas>` element in the browser and draws on it. If you use the element inspector in Dev Tools with your p5 project, you'll see that the HTML element `<canvas>` shows up in your `<body>` tag even though you didn't write it in your HTML file. You may not ever need to interact with the canvas element directly in your p5.js projects, but it's worth knowing that it's there.

_FYI:_
* Differences between p5.js and Processing: [Processing - p5.js transition](https://github.com/lmccart/p5.js/wiki/Processing-transition)
* The HTML5 Canvas element without p5: [HTML5 Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)

##### Next steps
See the [p5.js Reference](http://p5js.org/reference/) for a list of methods available. You'll notice the similarities to Processing; many of the drawing methods -- like `rect()`, `line()`, `ellipse()`, etc -- are exactly the same. The [mouse and keyboard methods](http://p5js.org/reference/#group-Input) are also very similar, and are a good place to start. Take a look at the many [examples and demos](http://p5js.org/learn/#examples) for more ideas.