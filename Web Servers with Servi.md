If you've hosted a web site with a company like Dreamhost, Bluehost, or GoDaddy, you may be familiar with uploading files via FTP and having them immediately appear on your web site. That's because in [shared hosting services] (https://en.wikipedia.org/wiki/Shared_web_hosting_service) like these, the server set-up has been done for you behind the scenes. 

We're going to do things differently in order to explore how a server works. Instead of using a pre-installed web server software, we're going to program our own simple server using Node.js and a tool to simplify the process of building a web server in Node, called Servi.js.

### What is Node?
Javascript has been around since the early days of the web. Until recently, it was something used exclusively in a web browser -- on the *"client side"* or *"front end"*, as you'll hear it called. With [Node.js](http://nodejs.org/), Javascript runs on the server side, or *"back end"*. Node is a new player in server-side programming languages; some of the more established ones you may have heard of are PHP, Ruby, and Python. 

One nice thing about node is that, since it's Javascript, the programming language is the same on both the front end and back end. That makes it a great choice for this class, where we're learning a lot of things quickly about both the client side and the server side.

### What is Servi?
ITP student Sam Lavigne and faculty member Shawn Van Every developed [Servi.js](https://github.com/antiboredom/servi.js/wiki) to wrap some of the common tasks for building web servers in Node.js. Anything you can do in Servi, you can do in regular Node; Servi just saves you some steps. 

## Using Servi
Just as Servi.js saves you some steps in Node.js, the Servi IDE (*Integrated Development Environment*, aka *Text Editor*) takes care of a few more tasks in Servi.js, so you can focus on your code. It's similar to the Processing IDE in that you write your code and run it all in a self-contained environment. Since its real utility is running on the web, though, you'll often export your code from the Servi IDE and upload it to your server via FTP. 

#### Hello World
1. Download Servi https://github.com/antiboredom/servi.js/releases
1. Open Servi and in the new server.js document, type:

        function run(request) {
            request.respond("Hello World");
        }
    Save the file. A new project directory will be created.
    
    ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/servi-hello.png)
1. Click the Run button

    ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/servi-run.png)
1. In the Servi app, a browser window will now appear with the text "Hello World".

    ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/servi-browser.png)

#### A File Server
Our first use for Servi is going to be to serve static HTML files on Digital Ocean. We're going to tell Servi which directory to look in to find the files we want to display. We can do it in one line of code.

1. Start a new Servi project and in server.js, type:
   
    `serveFiles("public");`
   
   and save the new project.
1. Now servi will look in a directory called "public" for the files. That directory doesn't exist yet, so we need to create it. Outside of Servi, navigate to the Servi project directory that you created, and make a directory called "public" (You can call it anything you want as long as it matches the name in the code. You might call it "www", for example.)
1. Servi is set up to recognize a page called *index.html* as the home page in a directory. Create an HTML page called "index.html" and save it in your "public" (or whatever you named it) directory. Here's a simple HTML page you can copy-paste: https://github.com/robynitp/networkedmedia/blob/master/01-html/basic.html
1. When you run the Servi project with *index.html* your *public* directory, you'll see the contents of the index page in the built-in browser

    ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/servi-file-server.png)

1. For pages not titled "index", change the address on the browser navigation bar, adding the name of the file you want to view at the end:

    ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/servi-other-page.png)

### Exporting from Servi IDE
Now we need to get the project from the Servi IDE out to the real web. Here's how:

1. Under the *File* menu in Servi, choose *Export*. 
1. This will create a new file, called server-exported.js, along with the other files and directories in the project: 
    * __server.js__ Your main javascript file, works only within Servi IDE.
    * __public/__ The directory you created with 1 or more html files
    * __node_modules/__ Directory created by Servi
    * __package.json__ File created by Servi
    * __server-exported.js__ A version of your original servi.js file, created by Servi. This one will work outside the Servi IDE.
1. Upload **all** of these files to Digital Ocean via FTP (Cyberduck)
1. In the command line, ssh to your server (see [[Digital Ocean Set up]] for more info) and navigate to the folder that contains *server-exported.js*. Once there, type:

    `node server-exported.js`

1. Now type your server's IP address into a browser window to see if your server is serving files. You may need to add the port number 3000 after the IP address. For example, 123.45.12.12:3000 

#### Keep it running
The default behavior of Node is to kill the script when you log out of ssh or quit Terminal. That's fine for short-term use, but to keep your web site up and persistent, install [Forever](https://github.com/nodejitsu/forever). Here's how: http://www.hacksparrow.com/keep-node-js-script-running-after-logging-out-from-shell.html

Once you have forever installed, you'll run your script using `forever` instead of `node`. Forever runs the node script for you. So, instead of: 

    node server-exported.js

use:

    forever start server-exported.js

**Translation:** Use the program `forever` --> call the `start` command --> start the script called `server-exported.js`

When you need to stop a script, use `stop` instead of `start`. If you're not sure if forever is running any scripts, you can ask for a list of currently running scripts:

    forever list

#### Organizing your files
Now that you're ready to put some projects online, check out this [guide to organizing your files on the server](https://github.com/lmccart/itp-networked-media/wiki/Server-file-organization)