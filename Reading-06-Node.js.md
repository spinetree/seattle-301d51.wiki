# Node.js

_Javascript runtime/shell/environment_ - someone took the parts of google chrome that run javascript and made them standalone so you can run javascript apps anywhere.

**NVM** - lets you have multiple node instances running in different places (useful if you're building apps that need different node versions/configs to work)

**NPM** - package manager, gets and updates software. Can install globally or locally to a particular project

**package.json file** - lives in a project, tells npm what to install and how to configure

**dependencies** - things in package.json that tell what needs to be installed for this thing to work

Why Node.js:

**super performant** - handles multiple connections much better than, say, PHP

Minimal Node Server looks like this (from https://www.sitepoint.com/an-introduction-to-node-js/)

`const http = require('http');

http.createServer((request, response) => {
  response.writeHead(200);
  response.end('Hello, World!');
}).listen(3000);

console.log('Server running on http://localhost:3000');`