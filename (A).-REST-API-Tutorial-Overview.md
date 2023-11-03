# Introduction
Before venturing into this tutorial, let us expand on understanding an API, REST, REST API, and REST API with Flask.

# What is an API?

**API** stands for '**Application Programming Interface**.' It is a set of rules, routines, and tools for building software programs. APIs enable software applications to communicate and share data and functionality, as shown in the diagram below.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/REST%20API%20Overveiw-1.png">
</p>

APIs define the methods, functions, and data structures for interacting with a specific software component or service. They offer an easier way for developers to use another software system without worrying about the technical intricacies.

## Example: 
Let’s assume you have a mobile app that needs to access data from a server. In this scenario, the API acts as a middleman between the app (the client) and the server, allowing them to exchange data and information.

Once again, APIs are a bridge for software applications to communicate and share data with other systems or services. They are essential in software development and fundamental to creating efficient and feature-rich applications.

# How does an API work?
First, APIs come in various types, each serving specific purposes and use cases. The standard APIs are Web APIs, which use an HTTP protocol to enable communication between applications over the Internet. Web APIs allow applications to access endpoint URLs for sending and receiving requests and responses. Each endpoint corresponds to a particular operation or functionality provided by the API.

This tutorial will primarily focus on Web APIs (Restful APIs). For an in-depth understanding of APIs types, follow this link: [Common Types of APIs](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/(M).-Types-of-API's).

## Here are the basic steps of how an API works:
1. The **source API** publishes the [API documentation](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/Curro-Midrand-API-Reference), which defines the rules and specifications for interacting with an API. The documentation includes information about available endpoints, request methods, data formats, authentication requirements, and usage policies.
2. An **API consumer** or client (such as a mobile or web app) sends a call (an [HTTP request](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/Curro-Midrand-API-Reference#http-request-methods)) to the API. The request includes an endpoint URL, parameters, headers, and sometimes an API key or authentication token.
3. An **API server** processes the incoming request. It determines if the request is valid and if the consumer has the required permissions and performs the required actions.
4. After processing the request, an **API server** generates a response. The response usually includes an [HTTP status code](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/Curro-Midrand-API-Reference#kurro-api-http-status-codes), confirmation of the action's success status, headers, and the requested data. The data can be in various formats, such as [JSON](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/(E).-What-is-JSON), [XML](https://en.wikipedia.org/wiki/XML), or [HTML](https://en.wikipedia.org/wiki/HTML), depending on the API's design.
5. An **API consumer** receives the response from the API and can then use the provided data or functionality in its application. For example, if it's a weather API, the consumer's application can display weather information to the user.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/REST%20API%20Overveiw-2.1.png">
</p>

## Example: 
The following example illustrates a basic '**Python library**' that saves data to a database. The '**Library**' has an API: the '**`save_to_db`**' and '**`get_from_db`**' functions, which it makes available to other programs (or parts of programs); so, those programs should use these functions to store and retrieve data from a database.

```python
def save_to_db(what_to_save):
    pass

def get_from_db(query):
    pass
````

Therefore, the library exposes its functions through an API, enabling other programs to use its functionality without writing their database access code. That reduces code duplication and simplifies the building of more complex applications by leveraging the library's functionality. The following diagram illustrates this concept.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/What's%20an%20API-1.png">
</p>

# What is REST?
**REST** is an acronym for **Representational State Transfer**, a software architectural style for building web applications. It is a set of constraints that define how web services should communicate, built around the concept of **resources** and identified by URIs (**Uniform Resource Identifiers**). Therefore, REST applies when making web APIs, allowing different software systems to communicate over the internet.

The main idea behind REST is to use [HTTP](https://en.wikipedia.org/wiki/HTTP) as a communication protocol between the client and the server. RESTful services allow access and manipulation of a set of resources with a uniform interface, which comprises the following basic operations (HTTP methods):

**GET:** retrieves a resource from the server.

**POST:** sends data to the server for processing; used for creating new resources or submitting data to a server for processing.

**PUT:** updates a resource on the server, applicable when modifying an existing resource, and creates a new one if it does not exist.

**DELETE:** deletes a resource on the server.

**PATCH:** partially updates a resource on the server, applicable when you want to modify only part of a resource without affecting the rest.

**OPTIONS:** retrieves the HTTP methods supported by a resource. That is useful for knowing the operations performed on a resource.


# What is a REST API?
A **REST API** is a web API that follows the principles of the REST architecture (**built around the concept of resources**), uses HTTP (**Hypertext Transfer Protocol**) as its communication protocol, and relies on a **client-server architecture**. 

## What is a Resource?

In a REST API, a resource is an object or representation of data that clients can access and manipulate using HTTP methods (GET, POST, PUT, DELETE, etc.) through a unique URI (Uniform Resource Identifier). A resource can have a unique identifier, such as a user, a product, a blog post, or a photo.

For example, an e-commerce website might have a "**products**" resource that allows clients to retrieve, create, update, or delete products. Each product would have a unique URI, such as **`/products/123`**, where 123 is the product ID.

A client can interact with a RESTful API by forwarding a request to a specific URL, along with any required parameters and authentication credentials. The server will respond with a representation of the requested resource in a particular format, such as JSON, XML, or HTML.

## What is a Client?

In a REST API, a client is a software application that makes requests to a server for resources or services over the HTTP (Hypertext Transfer Protocol) protocol. The client can be a web browser, a mobile application, a desktop application, or any other software that can send and receive HTTP requests.

# The main characteristics (or constraints) of a REST API are:

**Client-Server:** The client and server should be separate and interact through a standardized interface.

**Stateless:** Each request from the client to the server should contain all the necessary information to complete the request, and the server should not store any client context between requests.

**Cacheable:** Responses from the server should be explicitly marked as cacheable or non-cacheable, which allows for the efficient use of caching mechanisms.

**Uniform Interface:** The interface between the client and server should be consistent, with resources identified by URIs and represented in a standardized format, such as JSON or XML.

**Layered System:** The system's design should have multiple layers, each responsible for a specific function. That allows for the separation of concerns and increased flexibility.

# What is a Flask REST API?
Flask is a popular web framework for Python that allows you to create web applications and APIs. A Flask REST API is a web API built using the Flask framework that adheres to REST principles (Representational State Transfer), an architectural style for building distributed systems.

Flask provides several extensions that make it easy to build a REST API, such as Flask-RESTful and Flask-RESTPlus. These extensions offer features such as request parsing, input validation, and documentation generation that simplify building a REST API.

Overall, a Flask REST API allows you to expose your application's functionality to other applications or services in a standardized and easily accessible way.

# What is a Flask Stores REST API?
It is a web application programming interface (API) built using Flask, a popular Python web framework, which allows users to interact with a database of stores using RESTful principles.

With a Flask Stores REST API, the data store might be a database, file system, or any other type of persistent data storage. The API provides a set of endpoints (URLs) that map to specific resources in the data store, and clients can use HTTP methods such as GET, POST, PUT, and DELETE to interact with these endpoints and perform various CRUD (create, read, update, delete) operations.

For example, Kurro Flask Stores REST API is a store-related website that allows customers to add stores and items. The API provides endpoints for retrieving store and item information, adding items to a shopping cart, and checking out, among other operations. Other applications could also use the API to perform inventory management or order-tracking tasks.

To interact with the Kurro Flask Stores REST API, users can send HTTP requests to specific endpoints defined in the API, such as **`/stores`** to retrieve a list of all stores or **`/stores/string: name/items`** to retrieve a list of items associated with a specific store. The API then responds with data formatted in a specified way, such as JSON.
