Welcome to the MVC-NodeJS wiki!

Creating an MVC framework for our Node.js page - getting ready for scalability

Having got our simple webpage working in Node.js, it’s now time to think bigger. But we can’t very well create an entire website in just one file, so let’s look at how to create a framework upon which we can base our future development.

If you’ve spent much time as a developer you’ll know that the key to maintainability is separation of concerns across your projects. If you’ve been developing a long time, since before such architectures were really discussed, then you probably learned the hard way. Anyhow, what we mean, and what we want to achieve is to separate out our data, logic and presentation.

MVC – The Model-View-Controller approach
A very popular approach for web sites & web apps – and the one we’ll be working with – is MVC, which stands for model, view, controller. This makes distinctions between the model (data), view (presentation) and controllers (logic).

The diagram below shows how a standard MVC request/response loop looks: 
MVC diagram

In short these are the steps:

Request comes in to the Controller
Controller makes a request to the model
Model returns a response to the controller
The controller (normally) performs some operations using the response from the model
The controller sends a response to the view
The view renders the response
In Node.js, because we are also creating the webserver too, we need to add three steps in at the beginning:

Request comes in to server
Server sends request to router
Router sends request to appropriate controller
Looking at this, we can see that we are going to need the following objects (or collections of objects):

Server – to listen to and respond to HTTP requests
Router – to send the incoming requests to the correct controller
Controllers – to perform operations & interrogate the data
Model – to provide the data
Views – to provide the HTML rendering we’re going to see in the browser
