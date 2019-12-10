* Roy Fielding helped write the first web servers
* the first part of a url tells the computer what protocol to use (ex: https)
   - capable of describing the location of something anywhere in the world from anywhere in the world (think GPS coordinates)                                                         ^^
* the web is built on an architectural system called REST            ^^
   - REST provides a definition of a “resource”, which is what those ^^ things point to.
* a web page is a 'representation' of a resource.  Resources are just concepts
* URLs tell the browser that there is a concept somewhere
   - browser can then go ask for a specific representation of the concept. Specifically, browser asks for the web page representation of the concept.
* typically a resource only has one representation
* 'web services' and 'APIs' allow machines to use the web just like people do
   - can use those same protocols to send messages back and forth to each other
   - no great techniques available to talk to _all computers_ at once
* one computer using another computer to fetch information from _another_ computer is called a redirect
* everything that machines need to talk about has a corresponding URL