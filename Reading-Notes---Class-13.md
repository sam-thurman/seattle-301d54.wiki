# UPDATE/DELETE

* the web is based on a very basic client/server architecture : 
1. a client (usually a Web browser) sends a request to a server (most of the time a web server like Apache, Nginx, IIS, Tomcat, etc.)(using http protocol)

 _On the client side, an HTML form is nothing more than a convenient user-friendly way to configure an HTTP request to send data to a server. This enables the user to provide information to be delivered in the HTTP request._

2. server answers this request in the same protocol(HTTP)

#### defining how to send the data (client side)

The `<form>` element defines how the data will be sent. (two most important attributes are `action` and `method`)

* `action` defines where the data gets sent (value must be a valid relative or absolute URL. If this attribute isn't provided, the data will be sent to the URL of the page containing the form; the current page.)
* the action value should be a file on the server that can handle the incoming data, including ensuring server-side validation
* `method` defines how the data is sent (HTML form data can be transmitted via a number of different ways set out by HTTP protocol)(the most common HTTP request methods are the GET method and the POST method)

`GET` method

* used by the browser to ask the server to send back a given resource
* the data is appended to the URL as a series of name/value pairs

`POST` method

* method the browser uses to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request
* if a form is sent using this method, the data is appended to the body of the HTTP request
* when the form is submitted using the POST method, you get no data appended to the URL

* whichever HTTP method you choose, the server receives a string that will be parsed in order to get the data as a list of key/value pairs
