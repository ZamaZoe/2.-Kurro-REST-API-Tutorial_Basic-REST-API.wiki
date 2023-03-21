Before we dive into this tutorial, let us get an understanding of what is a REST, Flask, Flask-Smorest API

What is REST API
A REST (Representational State Transfer) API (Application Programming Interface) is a type of web API that uses HTTP requests to perform data operations and exchange data between client and server. It is a set of rules and principles for building web services that allow communication between different systems over the internet. REST APIs are designed to be simple and efficient, making use of HTTP methods like GET, POST, PUT, and DELETE to interact with resources (data entities) represented by URIs (Uniform Resource Identifiers).

REST APIs are stateless, meaning that the server does not store any session information about the client. Instead, each request sent by the client contains all the necessary information to complete the request. This makes REST APIs highly scalable and easy to cache, as they can be processed quickly and efficiently by web servers and other infrastructure components.

What is a Flask Stores REST API
is a web application programming interface (API) built using Flask, a popular Python web framework, which allows users to interact with a database of stores using RESTful principles.

REST (Representational State Transfer) is a style of web architecture that utilizes HTTP requests to access and manipulate resources, such as data stored in a database. In the case of a Flask Stores REST API, the data store might be a database, file system, or any other type of persistent data storage. The API provides a set of endpoints (URLs) that map to specific resources in the data store, and clients can use HTTP methods such as GET, POST, PUT, and DELETE to interact with these endpoints and perform various CRUD (create, read, update, delete) operations.

To interact with the Flask Stores REST API, users can send HTTP requests to specific endpoints defined in the API, such as /stores to retrieve a list of all stores, or /stores/string:name/items to retrieve a list of items associated with a specific store. The API then responds with data formatted in a specified way, such as JSON.

For example, Kurro Flask Stores REST API is a store-related website that allow customers to add stores and items. The API provides endpoints for retrieving stores and items information, adding items to a shopping cart, and checking out, among other operations. Other applications could also use the API to perform tasks such as inventory management or order tracking.


***
What is a REST API?
What is an API?
API stands for "Application Programming Interface", but that's not an overly helpful name!

The most important part of the term is "Interface". Just as the interface to a car is the parts we humans interact with (steering wheel, pedals, gear stick), the interface to an application is the code that another application can interact with.

This way, any part of an application that can be "called" or "executed" from another application, is part of that application's API.

For example, let's say you make a simple Python library to save data to a database. This is what the library looks like:

def save_to_db(what_to_save):
    pass


def get_from_db(query):
    pass

Assume that the functions are implemented and they do something!

This "library" has an API: the save_to_db and get_from_db functions. These are the functions that the library makes available to other programs (or parts of programs), which those other programs should use to save and get data from a database.

If you look at it this way, almost everything in programming has at least an "interface".

As another example, when you code a class, it has an interface: the public attributes and methods.

So the key to an API is that it has to be publicly callable, and it allows the client (whoever calls it) to interact with the program that offers the API.

An API with Flask
When we make Flask apps, we also have some public functions that can be called. Our public functions are each associated to an endpoint, such as /store.

That way a client (such as another Python program, or even a web browser) can access the /store endpoint of our application, and we can run some code and return a value.

If our Flask app is hosted at http://my-flask-app.com, then accessing http://my-flask-app.com/store would execute the function associated with the /store endpoint in our app, and the client would receive the data returned by the associated function.

That data might look like this:

{
    "stores": [
        {
            "name": "My Store",
            "items": [
                {
                    "name": "my item",
                    "price": 15.99
                }
            ]
        }
    ]
}

The purpose of APIs
We've learned that we can make a Flask app and expose certain functions to the public by using endpoints. Clients can then make requests (we'll learn how later), and get data.

Clients can also send data, which the Flask functions can use.

But why? If you want to use certain functions, why not just code them in your application?

There's one main reason: so two or more clients can use the API without having to duplicate the logic that the API offers inside their own code.

Let's say you want to build a weather app.

You could try to install sensors at the top of your house, connect them directly to the computer running your code, and then offer weather info based on what the sensors say...

Or you could request weather data from the OpenWeatherMap API, just as tens of thousands of other devices do.

Much easier, and all you have to do is make a request to the API!

What is a client?
An API client can be any device, such as a web app or a mobile app.

Making an API for your own consumption
Many software companies make APIs that only they use (so they aren't fully public).

Here's an example. You're making a multiplayer mobile game, and you need to store information about the moves that your character is making.

In your mobile app code, you could connect to a central database and store the moves there. Apps in other mobile devices would also connect to the central database and store (and read) the moves from there.

But what happens when you want to expand your app to other devices? Let's say, iOS and Android?

Then you've got to duplicate your database logic in two places: the two app codebases. The problem is compounded if you want to expand to computers, consoles, etc.

It's easier to have an API which exposes certain functions that let your app save and retrieve data from a database, and have all your devices use that same API.

It will be much simpler, and when you want to make database changes you most likely won't have to change the code of each mobile app.

What is REST?
Now that you know what an API is, a slightly more difficult question to answer is "What is a REST API?".

A REST API is just an API that follows specific conventions and has specific characteristics.

REST APIs deal in resources, so every individual "thing" that can be named is a resource. For example, stores, items, tags, users, or less concrete things like temporal services or collections of other resources.

The main characteristics (or constraints) of a REST API are:

Uniform interface. Whichever way clients should access a certain resource should also be the way the access other resources. Clients should have a single way to retrieve resources.
Client-server. Clients should know the endpoints of the API, but they should not be coupled to the development of the API. A client or a server may be swapped out for a different implementation without the other noticing.
Stateless. The server (API) doesn't store anything about previous client requests. Each client request is treated as a brand new client. If the client needs the server to personalize the response, then the client must send the server whatever information the server needs in order to do so.
Cacheable. The client or server must be able to cache the resources returned by the API. This is a very general constraint, but it's an important one.
Layered system. REST APIs may be developed as multiple layers, where each layer interacts [only with the layer above and below it](https://excalidraw.com/#json=or3Umoigss4yIeuKg3cO8,qH6uDDCXc7DSjweqNvlmzw).
If you'd like to read a very complete and exhaustive guide about everything that a REST API is, check out [this guide](https://restfulapi.net/).

The API we'll build in this course
In this course we'll build a REST API to expose interactions with stores, items, tags, and users. The API will allow clients to:

Create and retrieve information about stores.
Create, retrieve, search for, update, and delete items in those stores.
Create tags and link them to items; and search for items with specific tags.
Add user authentication to the client apps using the API.
The API will have the endpoints shown below.

WHAT DO THE LOCKS MEAN?
It's usually important in APIs that only certain people have access to certain endpoints. For example, paying customers may have access to certain endpoints while free users may not.

We'll deal with user authentication in a later section, but that's what the locks (🔒) mean below.

One 🔒 means the user will need to have authenticated within the last few days to make a request.
Two 🔒🔒 means the user will need to have authenticated within the last few minutes to make a request.
No locks means anybody can make a request.
