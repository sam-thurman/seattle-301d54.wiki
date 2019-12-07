# Heroku deployment
### steps
1. first, create a Javascript file (`server.js` would be a good name or some variation on that)
`var http = require("http");

http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.write("It's alive!");
  response.end();
}).listen(3000);`

^^this is a super basic server, when ran with node, it will display "It's alive!"

run node `server.js` in your terminal to check and see if it's working. It should open in your browser, displaying the `response.write` message
