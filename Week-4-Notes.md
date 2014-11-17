### APIs
**Read:**
* [[Ajax, JSON, APIs]]
* [Ajax in p5.js](https://github.com/lmccart/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON#ajax-with-p5js)
* [[Instagram API How-to]]

#### Publishing JSON data

**Creating a JSON file**

Part of the assignment this week is to publish some JSON data. You don't necessarily have to write the JSON from scratch. If you have data in a spreadsheet, you can convert it to JSON. In your spreadsheet program, export the file as CSV, open the CSV file in Sublime or other text editor, copy the contents, and paste it into this [online CSV-to-JSON converter](http://codebeautify.org/csv-to-xml-json). Then click "Download" or just copy and paste the resulting JSON into a new file and save it with the file extension `.json`. 

If you prefer, you can write JSON in a text editor, or use the online JSON editing tool, [JSON Editor Online](http://www.jsoneditoronline.org/). 

Refer to the [notes on JSON](https://github.com/robynitp/networkedmedia/wiki/AJAX%2C-JSON%2C-APIs#json) as a formatting guide.


**Publishing JSON**

Post your JSON to [gist](https://gist.github.com/). Gist is a service run by github that lets you post code snippets online; you can log in with your github account. Paste your code, click "Create Public Gist", and you'll see that your code has a URL. From there, you can edit as needed. Notice at the top of the text area, there's a button called "Raw" -- that will give you the URL to the plain JSON, which can be used in Javascript. Be aware that the raw version is specific to a particular revision -- if you update the gist, you'll get a new raw URL.

For example, here's the link to my gist with some json text: https://gist.github.com/robynitp/10153952

... and here's the link to the raw version of the gist: https://gist.githubusercontent.com/robynitp/10153952/raw/f3acabec34265c0956ab0082d0759a8611157488/weather_example.json

Paste the link to your Gist (regular version, not raw) on [[Class JSON feeds]]. 

#####JSON Tools
- Chrome extension for viewing JSON files in the browser: https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en

#### Available APIs
Try out some of these APIs or find others on your own:

* [OpenWeatherMap](http://openweathermap.org/API) | [Example](https://github.com/robynitp/networkedmedia/tree/master/8-apis/01weather)
* [Sunlight Foundation](http://sunlightfoundation.com/api/ "Sunlight API") | [Example](https://github.com/robynitp/networkedmedia/tree/master/8-apis/02capitol_words)
* [NY Times](http://developer.nytimes.com/docs/read/article_search_api_v2) | [Example](https://github.com/robynitp/networkedmedia/tree/master/8-apis/04_nytimes)
* [Instagram](http://instagram.com/developer) | [Example](https://github.com/robynitp/networkedmedia/tree/master/8-apis/03_instagram)
* [Foursquare](http://developer.foursquare.com "Foursquare API") 
* [YouTube](https://developers.google.com/youtube/v3/getting-started) | [jsfiddle example](http://jsfiddle.net/rover/cf8u2z0d/) (uses jQuery)
* [Google Maps](https://developers.google.com/maps/documentation/javascript/tutorial) | [jsfiddle example](http://jsfiddle.net/rover/F9sPP/)

Also see **[NYC Open Data](https://nycopendata.socrata.com/)**, where you can get NYC-related datasets, some downloadable and others available as URLs.