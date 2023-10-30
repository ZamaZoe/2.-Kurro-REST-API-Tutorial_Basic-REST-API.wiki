# How to Obtain Client Data from the REST API
* A RESTful API offers several methods for receiving client data. The specific approach depends on the requirements and design of the API.
* Previously, we received client data in a JSON body (**`Request Body`**), which enabled us to create the [store](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/How-to-Create-Stores-in-a-REST-API) endpoint.
* How the client sends their data to us determines how we will code a route for that endpoint.
* For this request, the client will send us data in two ways: in a **`Request Body`** and **`Dynamic URL`** Parameters.
* The following link provides further information on the typical techniques for retrieving client data from a REST API: [Common ways of receiving client data from a REST API](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/The-Ways-of-Receiving-Client-Data-in-a-REST-API/_edit). 

## What does a dynamic URL look like?
### Here are a couple of examples of dynamic URLs:

1. **`/store/Kurro Stores/item`**
2. **`/store/another-store/item`**
3. **`/store/a/item`**

In these three URLs, the store's name is **`Kurro Stores`**, **`another store`**, and **`a`**. 

Flask enables us to define dynamic endpoints and get client information from URLs directly. That allows us to make more intuitive URLs for users. For example, it is better to make an item by going to **` POST /store/Kurro Stores/item`** rather than going to **`POST /add items`** and then passing in the store name in the JSON body. 

# Additional Info: The Ways of Receiving Client Data in a REST API
* **Dynamic URL Parameters**: Path or route parameters can create flexible endpoints in a REST API. They are placeholders within the URL path that the client can replace with specific values when making requests. Dynamic URL parameters help create more expressive and resource-oriented APIs. For Example, **`POST http://127.0.0.1:5000/store/Kurro Stores/item`**.
* **Query parameters**: are a set of key-value pairs that are appended to the end of the URL. They are used to providing additional information or filter the requested data. To precisely add a query parameter to the end of a URL, the query parameter has to be preceded by a question mark (**`?`**), followed by a query. You can add multiple parameters by adding an (**`&`**) query parameter between each query. For example,
 **`POST http://127.0.0.1:5000/store?name=Kurro Stores`**.
* **Request Body**: It is more applicable when sending complex or enormous data from the client to the server. The HTTP request methods **`POST`**, **`PUT`**, and **`PATCH`** usually come with a request body in either JSON or XML format.
* **Request Headers**: When making an HTTP request, clients can include essential details in the headers. Request Headers may comprise authentication tokens, content types, or custom metadata. The server can access these headers to extract the data.
* **Form Data**: In a REST API, form data are a viable option for transferring data from a client to a server. Clients typically send form data using the **`application/x-www-form-urlencoded`** or **`multipart/form-data`** content type.

