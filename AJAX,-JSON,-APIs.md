### APIs
API stands for Application Programming Interface. Specifically, we're talking about Web APIs, also known as Web Services. This lets you do something like display your recent tweets on your personal website or allow users to login using their Google accounts. 

APIs allow you to use a particular site's services without leaving your own site. To do that, you have to request data from the site in the way that they want you to. Tons of services out there offer APIs to developers. Check out [Foursquare](http://developer.foursquare.com "Foursquare API"), [Google](https://developers.google.com/apis-explorer/#p/), [Sunlight Foundation](http://sunlightfoundation.com/api/ "Sunlight API"), and [OpenWeatherMap](http://openweathermap.org/API)

*   [What is an API? ](http://www.lynda.com/HTML-tutorials/What-API/619/61889-4.html "what is an API") video on Lynda.com (2m 43sec)
*   [Using APIs](http://gigaom.com/2010/10/29/using-apis-not-quite-as-hard-as-it-looks/ "using APIs")
*   An example API, Sunlight Foundation. An overview of the info available through their API: [http://training.sunlightfoundation.com/module/unlocking-api/](http://training.sunlightfoundation.com/module/unlocking-api/)

### AJAX
AJAX (Asynchronous JavaScript And XML) refers not to a single technology, but to a methodology of working with the web.  It is an approach useful for creating web-based applications by setting up ways to communicate with a remote server.  In some ways, then, we are simply continuing with the idea set up in the last unit.

AJAX is useful for web apps because it allows you to retrieve information from the server without reloading your webpage (hence the "Asynchronous" qualifier). Prior to AJAX, accessing a server-side database could only be done when changing URLs. The ability to get and display new data without changing pages has led the web to move away from the pure hyperlink and move towards custom links that use JavaScript to change some of the page, but not all of it.

### JSON
[JSON](http://en.wikipedia.org/wiki/JSON), or “Javascript Object Notation” is a text format that was designed to send data in Javascript code. The format has evolved to be used on its own in a variety of different languages and applications. It's still ideal for Javascript, though, because it is literally the piece of code (text) you'd use to create an **object** in Javascript.

Objects in JSON consist of name/value pairs. An object is enclosed in curly brackets, `{ }`. Each name is followed by a colon (`:`)  and the name/value pairs are separated by a comma (`,`). A simple object example:

```javascript
{
    "name":"Grand Central Terminal",
    "location": "87 E 42nd St"
}
```

Arrays are enclosed in square brackets, `[ ]` with a comma (`,`) separating the elements. An array of objects inside an object looks like:

```javascript
{
"locations": [
  {
    "name":"Grand Central Terminal",
    "location": "87 E 42nd St"
  },
  {
    "name":"Penn Station",
    "location": "1 Penn Plaza"
  }
]}
```

`locations` is a property that contains an array of objects. 

If this were JSON data we loaded into a Javascript application, it would be stored in a variable, like this:

```javascript
var mydata = {"locations": [
  {
    "name":"Grand Central Terminal",
    "location": "87 E 42nd St"
  },
  {
    "name":"Penn Station",
    "location": "1 Penn Plaza"
  }
]};
```
Now you can access it with the variable `mydata`: 

```javascript
alert('I am at' + mydata.locations[0].name);
```
### Parsing JSON
Parsing JSON just means being able to access the elements of a Javascript object. For a detailed example of drilling down through an object to access its data, see [Parsing a JS Object](http://jsfiddle.net/rover/d6gN5/) on jsfiddle.

### Next steps: Ajax in P5, Ajax in jQuery
Read Lauren McCarthy's document on using [Ajax in P5 and jQuery](https://github.com/lmccart/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON#ajax-with-p5js)
