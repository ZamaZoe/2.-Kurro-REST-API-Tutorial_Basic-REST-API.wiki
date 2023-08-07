# Introduction
Welcome back!

The last thing we will consider in our first REST API is returning data that uses some filtering. Previously, we used our first endpoint to get all the stores.

```python
# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

```

This section will teach us how to retrieve a particular store and its items using URL parameters. We will code two endpoints, one for retrieving an individual store and another for retrieving products in a store. We'll use the Insomnia Client to test the functionality of these endpoints. Here are the steps to retrieve a specific store and its items:

#  The Steps to Retrieve a Specific Store and Its Items

## **Step 1**: Define the route and code the endpoint for retrieving a specific store. 

1. Define a **`GET`** route using the **`@app.get`** decorator; our route expects a **`store`** as a parameter.

```python
@app.get("/store/<string:name>")
```

2. Let us create a **`GET`** function for this route, '**`def get_store(name)`**,' this will execute when the client (Insomnia) makes a **`GET`** request to this route.

```python
def get_store(name):
    
```
3. Next, we will use a for loop to iterate through the store's list or data structure and locate a store with a specific name that matches. We verify if the "**`name`**" attribute of the store matches the **`name`** parameter from the URL.

```python'
for a store in stores:
        if store["name"] == name:
```

4. When the search locates a store with the specified name, flask will return a JSON response containing the items related to that store.


```python
return store
```

5. Suppose the client or the user sends a URL to us with a store name that does not exist yet; as a precaution, we can include another message that says 'Store not found' at the end of our function.


```python
    return {"message": "Store not found"}, 404
```

### Here is the code for this endpoint

```python 
@app.get("/store/<string:name>")
def get_store(name):
    for a store in stores:
        if store["name"] == name:
            return store
    return {"message": "Store not found"}, 404
```

## Step 2: Define the route and code the endpoint for retrieving specific items in a store. 



1.  Here, we also define a GET endpoint at the path /store/<string:name>/item.
```python
@app.get("/store/<string:name>/item")
```
2. When a GET request is made to this endpoint, it searches for a store with a matching name in the stores list.

```python
def get_item_in_store(name):
    for store in stores:
        if store["name"] == name:
```
3. If a store with the specified name is found, that will create a dictionary, store["items"], and then flask will return a JSON response containing the "items" associated with that store.

```python
return {"items": store["items"]}
```
4.  If a store with the specified name is not found, it returns a JSON response with a "message" indicating that the store was not found and a status code of 404 (Not Found).

```python
return {"message": "Store not found"}, 404
```

### Here is the code for this endpoint

```python

@app.get("/store/<string:name>/item")
def get_item_in_store(name):
    for store in stores:
        if store["name"] == name:
            return {"items": store["items"]}
    return {"message": "Store not found"}, 404
```

5. We will now use the Insomnia client to test our endpoint. Remember to restart your app before moving forward with the next step. Below are the steps to test your endpoint.

## Step 3: Test the functionality of your endpoint by using the Insomnia client.
Here, you will begin by creating an endpoint and then test the functionality of your endpoint.

### Step 3.1

1. To create an endpoint for retrieving a specific store, click the '****`GET /store Get all store data`****' endpoint and select the 'Duplicate' tab. Alternatively, type '****`Ctrl+D`****' on your keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Duplicate%20the%20Get%20all%20store%20dat%20endpoint%20-1.png">
</p>

2. Enter the new title name for this endpoint as '**`/store/<name>`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Rename%20the%20endpoint-%20for%20getting%20a%20specific%20store-12.v1.png">
</p>

3. On the Request Line, keep the HTTP method as it is, '**`GET`**,' and then enter our dynamic URL and the endpoint for retrieving a specific store, '**`GET http://127.0.0.1:5000/store/Kurro Stores`**.' 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20URL%20and%20the%20endpoint%20-1.png">
</p>

4. To retrieve a specific store, select the '**`Send`**' tab. The server will receive the request and return a message in JSON format.

### Results: 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20-%20Retrieve%20a%20Specific%20Store%20070823-1.png">
</p>


