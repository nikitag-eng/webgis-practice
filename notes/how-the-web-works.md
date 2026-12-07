# How the web works

## Client and server
A client is a program, like a browser (Chrome, Edge), that asks for web pages or data. A server is a program that listens for requests and sends back responses. It often runs on another computer, but during development it can run on my own laptop. When I opened the Bengaluru page on Wikipedia, Chrome was the client and Wikipedia's computer was the server.

## Request and response
The client sends a request with a method (like GET) and a URL. The server sends back a response with a status code (like 200) and a body, which is the thing I asked for. For the Bengaluru page, the method was GET, the status was 200 OK, and the body was an HTML page.

## Status codes
A status code is a 3-digit number that says how the request went. 200 means it worked. 404 means "not found": I asked for something that doesn't exist, so the problem is in the asking. 500 means the server broke, so the problem is in the answering.

## API
An API is like a menu: a list of addresses a program can call to get or send data. It usually sends back JSON instead of a web page, for example api.github.com/repos/maplibre/maplibre-gl-js.

## JSON
JSON is a way to write data as text. It uses { } for a box with labels like "name": "Majestic", and [ ] for a list. It needs double quotes and no comma at the end.

## The terminal
The terminal is where I type commands instead of clicking. I used Command Prompt to make folders (mkdir), move between them (cd), and run Git and Node.

## Node and npm
Node.js runs JavaScript on my computer, outside the browser. npm comes with Node: it downloads packages and runs scripts like npm run dev.

## Vite
Vite runs my project on my laptop at an address like localhost:5173 and updates the page when I save. It also builds the final files for real users.

## Git commit
A commit is a saved snapshot of my project with a short message. My first commit was "Add README".

## The GitHub API answer
- visibility is "public". It's text, because it's in double quotes.
- watchers is a number, because it has no quotes.
- organization.login is "maplibre". It's nested, because it's inside the organization object.

## A real request I looked at
I opened the Bengaluru page on Wikipedia and looked at the first request in the Network tab. URL: https://en.wikipedia.org/wiki/Bengaluru, method: GET, status: 200 OK. It asked Wikipedia's server for the HTML page of the Bengaluru article.

![Network request](../Screenshot/network-request.png)