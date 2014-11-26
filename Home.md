# Comm Lab Networked Media Syllabus
Fall 2014

Monday 3:20 - 5:50pm, Oct. 27 - Dec. 8 (7 weeks)

Instructor: Robyn Overstreet, robynover at gmail

Office Hours: Tuesdays 12:30 - 2:30pm or by appointment. [Sign up for Office Hours](https://www.google.com/calendar/selfsched?sstoken=UUZlS25Jb1FWMUQzfGRlZmF1bHR8Mzc0YTU1MmZkM2EwNzBiNjNiYjM3YmU5NGZjNDk3NGQ) or email me to schedule a different time.

Google Group: https://groups.google.com/a/itp.nyu.edu/forum/#!forum/networkedmedia

Jump to [Weekly Schedule](https://github.com/robynitp/networkedmedia/wiki#weekly-schedule)

---
The network is one of our most fundamental mediums for interactivity. It makes possible our interaction with machines, data, and, most importantly, other people. Though the base interaction it supports is simple, a client sends a request to a server, which replies; an incredible variety of systems can be and have been built on top of it.

In this course, students will utilize JavaScript as both a client and server side programming language to build creative network systems. Additionally, HTML and CSS will be used to define the structure and visual interface.

---
## Grades
Grades will be determined according to the following breakdown:

* Regular Assignments 40%
* Participation and Attendance 40%
* Final Project 20%
* Please see [ITP’s statement on Pass/Fail](http://itp.nyu.edu/help/Help/PassFail) which states that a “Pass” is equivalent to an “A” or a “B” while anything less would be considered a “Fail”.

## Blogs
It is expected that everyone in the class will create and maintain a blog for their assignments.

## Listserv (Google Group)
This class is very participatory in nature and discussions will certainly take place outside of the classroom. Along with the blog, one of the primary vehicles for these discussions (as well as administrative issues) will be the Google group / listserv. Use the listserv to ask questions about homework assignments and try to answer other people’s questions when you can.

## Laptops and WiFi
Laptops and WiFi available are valuable tools for use in the classroom. Unfortunately, they can very easily be a distraction as well. Since this class is technical in nature and we’ll likely be trying code and looking at online resources laptops use will likely be very useful. We should though be courteous to one another and during discussion or student presentations laptops use should be curtailed.

## Weekly Assignments
We will have weekly assignments that are relevant to material from the previous class. These assignments are required and you should be prepared to show/talk about them in class. This is 40% of your grade.

## Attendance
Attendance is mandatory. Please inform me via email if you are going to miss a class. Habitually showing up late for class or an excessive number of absences will adversely affect your grade.

## Class Participation
This class will be participatory: you are expected to participate in discussions and give feedback to other students both in class and participate with their projects.  **Be cognizant of how you interact in class discussions.** If you find yourself commenting more frequently than most other people in the class, step back and give others a chance to contribute (even if you have something to say). If you tend to hesitate to join discussions, challenge yourself to jump in. Check out the [ITP Rules of Play](http://help.itp.nyu.edu/highlighted-faqs/rules-of-play) for more info on the participation philosophy.

Class participation (along with attendance) is 40% of your grade.

## Final Projects
Class will culminate final projects. You are expected to push your abilities to produce something that utilizes what you have learned in the class that is useful in some manner to yourself or the world. This will comprise 20% of your grade.

## Weekly Schedule
### Week 1: Client and Server

* What is "networked media"?
* Client-Server and HTTP
* Introduction to HTML and CSS

**Details:** [[Week 1 Notes]]

**Assignment**

1. Add the URL to your blog for this class to the [[Class Blogs]] page in this wiki.
1. Join the Google Group: https://groups.google.com/a/itp.nyu.edu/forum/#!forum/networkedmedia
1. Write a short response to the reading on your blog.
     * [As We May Think](http://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881/), Vannevar Bush, 1945 
1. Make some hypertext art. Create a basic web server with Servi, following the instructions in the notes, and publish some HTML and CSS. You can be as practical or as silly as you like; playfulness is encouraged. Make a blog post that briefly describes and links to your work. 

    *What's hypertext art?* Check out this [networked art inspiration](https://github.com/lmccart/itp-networked-media/wiki/Networked-inspiration)
1. Link to your assignment blog post(s) to on the [[Homework Week 1]] page.

### Week 2: Beginning Javascript
* HTML and CSS continued
* Programming in JavaScript 
* JavaScript Basics with p5.js

**Details:** [[Week 2 Notes]] -- read and follow the steps

**Assignment**

1. Read and write a short blog response to [Long Live the Web](http://jblomo.github.io/webarch253/slides/Long_Live_the_Web.pdf), Tim Berners-Lee, 2010
1. Create an animation using JavaScript and p5.js. Allow the user some ability to interact with the animation. You might start with a Processing sketch you've made in ICM and convert it to run in p5.js. Put your p5 project online and link to it from your blog

### Week 3: HTML meets Javascript: the DOM
* Manipulating the Document Object Model with Javascript
* The P5 DOM library
* JavaScript Events

**Details:** [[Week 3 Notes]]

**Assignment**

1. Read [Art and the API](http://blog.blprnt.com/blog/blprnt/art-and-the-api), by Jer Thorpe. For further context, take a look at some of the art projects that use APIs at Google's [Dev Art](https://devart.withgoogle.com/). Write a blog post that discusses Thorpe's piece _and/or_ one or more DevArt projects _and/or_ other projects you know about that make use of APIs.
1. Create an HTML/CSS page that can be manipulated with Javascript. Make it interactive, animated, or otherwise responsive to the user using event listeners and DOM manipulation. You can create it with or without p5.js and p5.dom.js. You are welcome to incorporate other javascript libraries as well.

### Week 4: Consuming Data
* Web Services, APIs: AJAX and JSON

**Details:** [[Week 4 Notes]]

**Assignment**

1. Read [The Web We Lost ](http://dashes.com/anil/2012/12/the-web-we-lost.html)and [Rebuilding the Web We Lost](http://dashes.com/anil/2012/12/rebuilding-the-web-we-lost.html) by Anil Dash. Write a brief response on your blog. \(There's also a [video version](http://dashes.com/anil/2012/12/the-web-we-lost.html) if you prefer\)  
1. Publish some JSON data online that your classmates can access. It can be anything: a list of classic movies, statistics on global warming, the number of steps you took in a day. It should be in valid JSON. Use http://www.jsoneditoronline.org/ to validate your JSON. Link your JSON document from your blog.
1. Create a page that uses JSON data from an outside source, like OpenWeatherMap, NYC Open Data, or Instagram, and manipulates DOM elements based on the data. For example, show images of snow when it's snowing outside.
  

### Week 5: Server-side Javascript
* Server Side Javascript
* Writing basic HTTP servers with Servi and Node.js
* HTML Forms

**Details:** [[Week 5 Notes]]

**Assignment**

Create a server in Servi to manage a simple web site. The site will have, at minimum, the following pages:
    * Home page
    * A static page, for example, "About" or "FAQ"
    * A set of dynamically generated pages that all have the same structure but contain different data. For example, in an online store, each product has its own page and all of the product pages use the same template.

The focus of this assignment is process over product. You will build out the site using an iterative process, starting small and adding new features to your project as you go. Instead of turning in a URL to a live server, as we've done in previous assignments, you'll turn in a link to a gist project containing 3 files. 

To complete this assignment, download this gist: https://gist.github.com/robynitp/4b3dd24b348c32fb1423 . You'll see that it contains 3 files, `server_v1.js`, `server_v2.js`, and `server_v3.js`. Each file is a version of the project that builds off the previous one. 

Build your project in 3 steps:

1. **Step 1** ( server_v1.js ) : Define at least 2 static routes in servi. One should be the route at the root level, with the path `'/'`, aka the home page. The initial set-up code is written for you in `server_v1.js`. See that file for more information and examples.

2. **Step 2** (server_v2.js) : Building off step 1, define a dynamic route in Servi. The route will use a variable in the format, `'/stuff/:something'`. See the file `server_v2.js` for details. There is also a related example in the repo for this course: [01-servi-userprofiles](https://github.com/robynitp/networkedmedia/tree/master/10-server-side/01-servi-userprofiles) 

3. **Step 3** (server_v3.js) : Working from your previous version, set up some data in an object or an array, and use the route variable to pull a particular piece of the data. See the file `server_v3.js` for details. There is also a related example in the repo: [02-servi-userprofiles-data](https://github.com/robynitp/networkedmedia/tree/master/10-server-side/02-servi-userprofiles-data).

### Week 6: Server-side Data Storage
* Data Storage
* Query Strings, GET vs. POST
* Project proposals

**Assignment**

TBA
<!--
### Week 6: Putting the pieces together
* Review and Wrap-up
* (time permitting) Serial: Interfacing with the Arduino

**Assignment**

1. Prepare for project presentation.
1. Document your final project on your blog. Start with the idea, include some demonstration documentation (pictures/video), describe how you feel about the project and where you want to go with it next. Link to the live version.
-->
### Week 7: Presentations


##Resources

###p5.js
* [p5.js reference](http://p5js.org/reference)
* [p5.js forum](http://forum.processing.org/two/)
* [p5.js on GitHub](https://github.com/lmccart/p5.js)
* [p5.js CDN](http://cdnjs.com/libraries/p5.js)

###Servi.js
* [Servi.js documentation](https://github.com/antiboredom/servi.js/wiki)
* [Servi-IDE examples](https://github.com/antiboredom/servi-ide/tree/master/examples)

###Tutorials, Books, Online Courses
* [Lynda.com](http://www.nyu.edu/lynda) Video courses in HTML, CSS, Javascript -- for access, log in through NYU at http://www.nyu.edu/lynda
* [CodeAcademy: JavaScript](http://www.codecademy.com/tracks/javascript)
* [How to learn JavaScript properly](http://javascriptissexy.com/how-to-learn-javascript-properly/)
* [JavaScript the right way](http://www.jstherightway.org/)
* [Code School](https://www.codeschool.com/paths/javascript)
* [JavaScript garden](http://bonsaiden.github.io/JavaScript-Garden/)
* [A re-introduction to JS by Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)
* [JavaScript 101 from JQuery](https://learn.jquery.com/javascript-101/)
* _book_ [JavaScript: The Definitive Guide](http://shop.oreilly.com/product/9780596000486.do)
* _book_ [HTML and CSS Visual Quickstart Guide](http://www.amazon.com/HTML-CSS-Visual-QuickStart-Edition/dp/0321928830), Elizabeth Castro
* _e-book_ [Eloquent JavaScript](http://eloquentjavascript.net), Marijn Haverbeke
* _book_ [Beginning JavaScript](http://www.amazon.com/Beginning-JavaScript-Paul-Wilton/dp/0470525932), Paul Wilton and Jeremy McPeak


###Tools
* [Github student developer pack](https://education.github.com/pack) - includes Digital Ocean $100 credit and more!
* Checking code: [JSLint](http://www.jslint.com/) / [JSHint](http://www.jshint.com)
* Browser debugging: Chrome Developer Tools ([tutorial](https://developer.chrome.com/extensions/tut_debugging)) / Firebug ([tutorial](http://www.developerfusion.com/article/139949/debugging-javascript-with-firebug/))
* Sharing code snippets (useful for asking questions): [gist.github.com](http://gist.github.com)
* Running Javascript snippets in browser: http://jsfiddle.net/