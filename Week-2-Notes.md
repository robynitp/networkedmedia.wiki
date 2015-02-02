Now that we have a sense of how a basic server works, we're going to work on the files we serve. We won't be doing much in Node and Servi; we're going to turn our attention to HTML and CSS.

### The Server Side ###
The only thing we'll need our server to do this week is serve static files. In Servi, that's basically one line of code:
```javascript
serveFiles("nameOfFolder");
```
Where _"nameOfFolder"_ is a folder where you'll store the HTML, CSS, and images you want to serve. For a step by step example, see the [code sample in the repo](https://github.com/robynitp/networkedmedia/tree/master/week2/01-servi/serve-files-from-directory).

### Going Live ###
Another difference this week is we're actually going to put our stuff on the web! That means setting up a server on a Digital Ocean account, the process for which you should have started last week. If you haven't completed the set-up yet, refer to the [[Digital Ocean Set-up]] page on this wiki.

<!-- - digital ocean

- using forever program -->