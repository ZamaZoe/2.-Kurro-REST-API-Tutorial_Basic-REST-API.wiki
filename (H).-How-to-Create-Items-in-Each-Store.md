# Introduction
Welcome back!

This section will teach you how to create items within a store. Again, we will continue to expand and develop our current code.

```python
from flask import Flask, request

app = Flask(__name__)

stores = [
    {
        "name": "Kurro Stores",
        "items": [
            {
                "name": "iMac",
                "price": 37.99
                }
            ]
        }
    ]


# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

# endpoint - Create a new store
@app.post("/store") 
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201
```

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

# Pre-requisite for this section
You must have Visual Studio Code and Insomnia client screens placed side by side, as shown in the following screenshot. Always be in the Insomnia client, running requests, testing your app, and ensuring your writing is correct.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Pre-requisite%20210923.1.png">
</p>

# About this task:
1. The client (Insomnia) will send us a dynamic URL with the **`store name`** to which they want us to add their new item.
2. They will also include the **`name`** and **`price`** of the new item in the `JSON body`.
3. Then, we will go through the stores one at a time until we find the correct one (whose name matches what the user gave us).

```python
stores = [
    {
        "name": "Kurro Stores",
        "items": [
            {
                "name": "iMac",
                "price": 37.99
                }
            ]
        }
    ]
```

4. We will append a **`new item`** dictionary to that store's items list. 
5. Below are the steps to create items within a store using a dynamic URL:

#  The Steps to Create Items within a Store
Here, we will add items to the store (Kurro Stores) that we hard-coded in the previous section; we will then create another new store and add more products to this new store. 

## Here are the steps for adding items to a store:

## **Step 1:**  Use the following steps to create a dynamic URL route pattern and code the endpoint for creating items within a store:

1. To define an endpoint that handles HTTP **`POST`** requests, use the **`@app.post`** decorator. The URL pattern contains a dynamic parameter '**`<string:name>`**,' where '**`name`**' is a variable that will hold the value (store's name) extracted from the URL. So, the route decorator is **`@pp.post("/store/<string:name>/item")`**, which is associated with the '**`create_item`**' function.

```python
@app.post("/store/<string:name>/item")
```

2. To create a function for this endpoint, use the Python keyword '**`def`**' and call it '**`create_item`**.' The function takes one parameter: the '**`name`**' value from the URL. That will execute when the client makes a **`POST`** request to this route.

```python
def create_item(name):
```

3. To retrieve the incoming JSON data from the request payload, use '**`request_data= request.get_json()`**.' That also assumes that the request contains valid JSON data.

```python
request_data = request.get_json()
```

4.Next, let us use a for loop to go through the store's list or data structure and locate a store with a matching name. Here, we verify if the store **`"name"`** attribute matches the **`name`** parameter from the URL.

```python
for store in stores:
        if store["name"] == name:
```

5. If a store with the same name is present, the function will create a new dictionary containing two keys, **`"name"`** and **`"price"`**, from the request data.

```python
new_item = {"name": request_data["name"], "price": request_data["price"]}
```
6. Then, we append a new item dictionary to the '**` items`**' list of the matching store

```python
store["items"].append(new_item)
```

7. Finally, we send a JSON response with the newly added item dictionary and a "201" status code to confirm the successful creation of the item. That marks the end of our function.

```python
 return new_item, 201
```

8. Suppose the client or the user sends a URL to us with a store name that does not exist yet; as a precaution, we can include another message that says '**`Store not found.`**' at the end of our function.

```python
return {"message": "Store not found"}, 404
```

9. Here’s the code for this endpoint.

```python
# endpoint - Create Items within a store
@app.post("/store/<string:name>/item")
def create_item(name):
    request_data = request.get_json()
    for store in stores:
        if store["name"] == name:
            new_item = {"name": request_data["name"], "price": request_data["price"]}
            store["items"].append(new_item)
            return new_item, 201
    return {"message": "Store not found"}, 404
```

10. We will now use the Insomnia client to test our endpoint. Remember to restart your app before moving forward with the next step. Below are the steps to test your endpoint.

## **Step 2:** Test the functionality of your endpoint by using the Insomnia client.
We will use our route plus an HTTP **`POST`** method to create our endpoint. We will then use the URL from the client, the JSON body, and a **`POST`** request to create an item. 

### Pre-requisite

* Dynamic URL Parameter: **`POST http://127.0.0.1:5000/store/Kurro Stores/item`**

* Request Body: Prepare the data to enter on the request body; the **`name`** and **`price`** of the item. 

* Resource name (route): **`POST/store/<string:name>/item Create item`**

### Here are the steps to create items using an HTTP **`POST`** request method:
1. To make a new HTTP request on the Insomnia client, click the plus sign and select the '**`HTTP Request`**' tab. Alternatively, type '**`Ctrl+N`**' from the keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20an%20HTTP%20request%20to%20make%20a%20new%20request%200707-1.png">
</p>

2. On the Request Line, select an HTTP **`POST`** method, and then enter our dynamic URL and the endpoint for creating items within a store; **`POST http://127.0.0.1:5000/store/Kurro Stores/item`**. Enter the route title for this resource; **`/store/<name>/item Create Item in store`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/select%20an%20HTTP%20Method%20POST%20and%20enter%20our%20Dynamic%20URL%20for%20creating%20items-1.png">
</p>


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/select%20an%20HTTP%20Method%20POST%20and%20enter%20our%20Dynamic%20URL%20for%20creating%20items.png-%20How%20it%20looks%20like-1.png">
</p>

3. On the Request Body, select the JSON tab and enter the **`name`** and **`price`** of the item you want to add to this store. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/ON%20the%20Request%20Body%2C%20select%20the%20JSON%20tab%2C%20and%20enter%20the%20name%20and%20price%20of%20the%20item%20-1.png">
</p>

4. Now, you can select the 'Send' tab to make a POST request to the endpoint URL. The server will receive the request, parse the JSON body, and process the data to create the item.

<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/assets/105212105/59af047a-90f2-46c3-b330-ee20f2f56b52">


### Results: 
The server will respond with an appropriate HTTP status code of **`201`**, indicating the successful creation of an item. The response will also include additional information, showing the added items within a store. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20Items%20in%20store%20-%20Status%20Code%20and%20Message%200607-1.png">
</p>


### Follow the steps below to create a new store and add items to it:
1. Let us go back to the endpoint we used to create the store.
2. On the Request Body, select JSON, enter the store's name, and hit the 'Send' tab.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20another%20store%200607-1.png">
</p>

### Results: 

Again, the server will respond with an appropriate HTTP status code of **`201`**, indicating the successful creation of the store. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20another%20store%20-%20Status%20Code%20and%20Message%200607-1.png">
</p>

3. Let us add items to the store using our dynamic URL and the Request Body, **`POST http://127.0.0.1:5000/store/Kurro Stores 2/item`** 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20items%20to%20another%20store%200607-1.png">
</p>

### Results:
The server responds with an appropriate HTTP status code of **`201`**, indicating the successful creation of an item. The response includes additional information, showing the added items within a store.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20items%20to%20another%20store%20-%20Status%20code%20and%20Message%200607-1.png">
</p>


4. Finally, we can retrieve all the stores using the **`/store Get all store data`** endpoint. Here, you will notice the list of all the stores we created; our first store has two items added to it, while the new store has one.


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20Store%20Data%200607%20-2.png">
</p>

5.  Our app shows successful interactions with our client (Insomnia).

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/VS%20Code%20-%20Status%20Codes%200607-3.png">
</p>

## Here is the code for this section: 

```python
from flask import Flask, request

app = Flask(__name__)

stores = [
    {
        "name": "Kurro Stores",
        "items": [
            {
                "name": "iMac",
                "price": 37.99
                }
            ]
        }
    ]


# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

# endpoint - Create a new store
@app.post("/store") 
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201

# endpoint - Create Items within a store
@app.post("/store/<string:name>/item")
def create_item(name):
    request_data = request.get_json()
    for store in stores:
        if store["name"] == name:
            new_item = {"name": request_data["name"], "price": request_data["price"]}
            store["items"].append(new_item)
            return new_item, 201
    return {"message": "Store not found"}, 404
```

# Conclusion
1. If the client provides a valid store name in the URL, there will not be a **`"404, store not found"`** error message.
2. When the For loop reaches '**`return new_item, 201`**,' the function will terminate.
3. If the store does not exist, the for loop will iterate through all the stores and return an error message.
4. So we don't need the '**`if/else`**' statements to check whether the store exists or doesn't exist before we return this message '**`return {"message": "Store not found"}, 404`**.'
5. There are other aspects of design that we have not addressed in this API; for example, what happens if the user sends us incorrect data or if two stores have the same name? Numerous errors are likely to occur. But you will learn about those complications as we go through the tutorial.

### You have successfully learned how to add items to a particular store. The upcoming section will show you how to retrieve a specific store and its products.