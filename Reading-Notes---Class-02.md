jQuery- a javascript file that you include in your web page
* lets you find elements using css style selectors and then do something with the elements using jQuery methods
* jQuery() lets you find one or more elements in the page.  It creates an object called jQuery which holds references to those elements. $() is often used as shorthand to jQuery()
ex)) $('li.hot') ---> would find all  of the <li> tags with a class of 'hot'
ex)) $('li.hot').addClass('complete') ---> method adds a new value to the class attribute of all <li> elements with a 'hot' class

-when you create a jQuery selection, the jQuery object holds references to the elements in the DOM, it DOES NOT create copies of them
*caching a jQuery object stores a reference to it in a variable
-to create a jQuery object you have to 
1. find the matching nodes in the DOM tree
2. create the jQuery object
3. store references to the nodes in the jQuery object

-if you want to use more than one jQuery method on the same selection of elements you can list several methods at a time using dot notation to separate each one
  ex)) $('li[id!="one"]').hide().delay(500).fadeIn(1400);

-jQuery's .ready() method checks that the page is ready for your code to work with
---> $(document).ready(function(){
   // your script goes here
   });
(p. 316-331 gives references for jQuery methods)
-in addition to hosting your jQuery file w your website, you can use a version that is hosted by other companies, but you should still include a fallback version
-a CDN(content delivery network) is a series of servers spread out around the world designed to serve static files (such as html, css, javascript, images, audio and video files)

-scripts should always go towards the bottom of your html file, right before the closing </body> tag
*script is not blocking other things from downloading
*the DOM already has loaded by the time the script is executed.

PAIR PROGRAMMING
-improves efficiency because of a deeper familiarity of the code base and more eyes on the code when debugging
-encourages engaged collaboration
-you get to learn from other students
-builds social skills
-prepares you for the industry where pair programming is very common
-creates work-environment readiness