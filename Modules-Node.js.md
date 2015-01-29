# Modules utilisés dans l'application

## Express

Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

> http://expressjs.com/

Install Express in the app directory and save it in the dependencies list:

    $ npm install express --save

## Socket.io

Socket.IO enables real-time bidirectional event-based communication.
It works on every platform, browser or device, focusing equally on reliability and speed.

> http://socket.io/

Now, in order to easily populate the dependencies with the things we need, we’ll use npm install --save:

    npm install --save express@4.10.2

## Async

Async is a utility module which provides straight-forward, powerful functions for working with asynchronous JavaScript. 

> https://github.com/caolan/async

Although originally designed for use with Node.js and installable via npm install async, it can also be used directly in the browser.

    npm install async

## QRimage

QR Code generator (png, svg, pdf, eps)
This is yet another QR Code generator.

> https://www.npmjs.com/package/qr-image

     npm install --save qr-image