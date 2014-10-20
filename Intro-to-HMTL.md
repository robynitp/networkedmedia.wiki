## Intro to HTML

HTML is a markup language. It’s not a programming language because it doesn’t understand logic; it simply contains information about the structure and display of a document. HTML is a type of XML, or Extensible Markup Language, which is just a more general markup language.

### Intro to Tags

HTML is made up of tags. Tags give information about the content and display of text. Tags are simply little pieces of text starting with the less-than sign (\<) and ending with the greater-than sign (\>).

	<p>This is the tag for a paragraph</p>

Of course, the greater than and less than signs are just text too, which means that an HTML page is essentially a text document. Look at an HTML page in a web browser, though, and it will interpret all those tags as instructions and display everything else. On the other hand, if you open a web page in a text editor like Notepad or BBEdit, you’ll see the tags themselves.

With a few exceptions, all HTML tags must have an opening tag and a closing tag. If you want to make text bold for instance, you’ll use the “strong” tag, \<strong\>, then type the text you want to make bold. When you are ready to go back to non-bold text, you’ll close the strong tag like this: `</strong>` and continue with your text.

So, in the text editor view, you’d see:

	<p>This paragraph has some <strong>bold information</strong> in it.</p>

But in the browser, you’ll see:

This paragraph has some **bold** information in it.

### The Skeletal System

There are a few main tags that every web page must have. They are \<html\>,\<head\>,\<title\>, and \<body\>. So the very simplest web page looks like this in text view:

	<!DOCTYPE HTML>
	<html>
	 <head>
		<title>The name of my page</title>
	 </head>

	 <body>
	  <p>Some information here.</p>
	 </body>
	</html>

Those few lines are the basics you’ll need to begin any web page. The first tag is the doctype, a special tag which tells the browser which version of HTML to use. In versions before HTML5, the doctype included a long URL that linked to the specification. In HTML5, all you need is:

	<!DOCTYPE HTML>