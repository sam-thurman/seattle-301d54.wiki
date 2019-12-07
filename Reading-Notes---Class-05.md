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

you can verify it is a working server by trying to access the site from your phone or other laptop

`https://###.###.#.###<IP address>:####<port number>`

2. install heroku and login in your terminal `heroku login`
3. if you want to add third party dependencies, you must install the plugins in the terminal or by adding a .json file with it's data and running `npm install`

when using heroku to deploy, you will be given a dynamically assigned port number, you can set the port number you want to be deployed at by setting the `port_ number` variable to a specific port. This shows the port being set to 3000:  `var port_number = server.listen(process.env.PORT || 3000);`

