# Introduction
Welcome back!

The last thing we will consider in our first REST API is returning data that uses some filtering. Previously, we used our first endpoint to get all the stores.

```python
# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

```

This section will teach us how to retrieve a particular store and its items using URL parameters. We will code two endpoints, one for retrieving an individual store and another for retrieving products in a store. We will use the Insomnia Client to test the functionality of these endpoints. Here are the steps to retrieve a specific store and its items:

# Pre-requisite 
You must have Visual Studio Code and Insomnia client screens placed side by side, as shown in the following screenshot. Always be in the Insomnia client, running requests, testing your app, and ensuring your writing is correct.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Side%20by%20side%20screen%20-4.2.png">
</p>

#  The Steps to Retrieve a Specific Store and Its Items

### **Step 1**: Use the following steps to define an endpoint (HTTP GET Request) for retrieving store information based on the name provided in the URL:

1. Define a route for an '**`HTTP GET Method`**' using the '**`@app.get`**' decorator; our route includes a variable '**`<string:name>`**,' and our pattern will be: '**`@app.get("/store/<string:name>")`**,' which means it expects a store name as a parameter in the URL. This name will populate the name parameter in the function.

```python
@app.get("/store/<string:name>")
```

2. Let us create a '**`GET`**' function for this route, '**`def get_store(name)`**,' which will execute when the client (Insomnia) makes a **`GET`** request to this route.

```python
def get_store(name):
    
```
3. Next, we will use a for loop to iterate through the store's list or data structure and locate a store with a specific '**`name`**' that matches. By doing so, we verify if the '**`name`**' attribute of the store matches the name parameter from the URL.

```python'
for a store in stores:
        if store["name"] == name:
```

4. When the search locates a store with the specified name, our function will return a JSON response containing the items related to that store.

```python
return store
```

5. Suppose the client or the user sends a URL to us with a store name that does not exist yet; as a precaution, we can include another error message that says '**`Store not found`**' at the end of our function.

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

### Step 2: Use the following steps to define an endpoint (HTTP GET Request) for retrieving items within a store based on the store's name:

1.  Define a route for an '**`HTTP GET Method`**' using the '**`@app.get`**' decorator; The route includes a variable, '**`<string:name>`**,' for the store's name and the path, '**`/item`**,' for retrieving items within the store.

```python
@app.get("/store/<string:name>/item")
```

2. Let us create a '**`GET`**' function for this route, '**``def get_item_in_store(name)``**,' which will execute when the client (Insomnia) makes a '**`GET`**' request to this route.

```python
def get_item_in_store(name):
```
3. Again, we will use a for loop to iterate through the store's list or data structure and locate a store with a specific '****`name`****' that matches. By doing so, we verify if the '**`name`**' attribute of the store matches the name parameter from the URL.

````python
for store in stores:
        if store["name"] == name:
````

4. Our function will return a dictionary (**`{"items":store["items"]}`**) containing the list of items associated with the matched store using the key '**`items`**'. Flask will convert that dictionary and return a JSON response. 

```python
return {"items": store["items"]}
```

5. Suppose the client or the user sends a URL to us with a store name that does not exist yet; as a precaution, we can include another error message that says '**`Store not found`**' at the end of our function.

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

6. We will now use the Insomnia client to test our endpoint. Remember to restart your app before moving forward with the next step. Below are the steps to test your endpoint.

## Step 3: Test the functionality of your endpoint by using the Insomnia client.
Here, you will begin by creating an endpoint and then test the functionality of your endpoint.

### Step 3.1: Create an endpoint for retrieving a specific store.

1. To create an endpoint for retrieving a specific store, click the '****`GET /store Get all store data`****' endpoint and select the 'Duplicate' tab. Alternatively, type '****`Ctrl + D`****' on your keyboard.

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
The server returned a successful HTTP status code of '**`200 OK`**,' containing the store information (**`items`**) and the store name (**Kurro Stores**).

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20-%20Retrieve%20a%20Specific%20Store%20070823-1.png">
</p>


### Step 3.2: Create an endpoint for retrieving a specific store and its items.

1. To create an endpoint for retrieving a specific store with its items, click the '**`GET /store/<name>`**' endpoint and select the 'Duplicate' tab. Alternatively, type '**`CTRL + D`**' on your keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Duplicate%20the%20Get%20a%20Specific%20Store%20endpoint-1v1.png">
</p>

2. Enter the new title name for this endpoint as '**`/store/<name/item>`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Rename%20the%20endpoint-%20for%20getting%20a%20specific%20store%20and%20its%20items%20-1.v1.png">
</p>

3. On the Request Line, keep the HTTP method as it is, '****``GET``****;' enter our dynamic URL and the endpoint for retrieving a specific store and its items, '**`http://127.0.0.1:5000/store/Kurro Stores/item`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20URL%20and%20the%20endpoint%20-1-%20store%20and%20its%20items%20-1.v2.png">
</p>

4. Select the '**`Send`**' tab to retrieve a specific store and its items. The server will receive the request and return a message in JSON format.

### Results: 
1. Again, the server returned a successful HTTP status code of '**`200 (OK)`**,' containing only the **`items`** from **`Kurro Stores`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20-%20Retrieve%20a%20Specific%20Store%20and%20its%20items%20-1.v2.png">
</p>


2. For the '**`Get all store data`**' request, the server returned a successful HTTP status code of '**`200 (OK)`**' containing stores (Kurro Stores) and items (store information).

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20Store%20Data%20080823.v1.png">
</p>

# Conclusion

1. The two endpoints are similar, so this exercise's primary goal was to show you the various requests you can make with the API.

2. It is advisable to return a dictionary instead of a list, even for a single object, as dictionaries offer more flexibility when you need to expand the code later.
3. Here is the link with the [Complete Code - Basic REST API](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/Complete-Code-%E2%80%90-Basic-REST-API)


