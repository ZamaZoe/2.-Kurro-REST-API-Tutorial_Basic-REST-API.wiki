# Introduction
Welcome back!

The last thing we will consider in our first REST API is returning data that uses some filtering. Previously, we used our first endpoint to get the stores' list. This section will teach us how to retrieve a particular store and its items using the information provided in the URL parameters.

```python
# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

```

#  The Steps to Retrieve a Specific Store and Its Items
In this task, we will create two endpoints: one for getting a single store and another for retrieving items in that store. To test these endpoints, we will use the Insomnia client.

## Prerequisites for this task:
For accurate writing and efficient testing, have Visual Studio Code and Insomnia client screens open next to each other.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Pre-requisite%20210923.1.png">
</p>

## Here are the steps to retrieve a specific store and its items:
### **Step 1**: Use the following steps to create a route and code the endpoint for filtering stores and their items:
1. Define a route for an '**`HTTP GET Method`**' using the '**`@app.get`**' decorator; our route includes a variable '**`<string:name>`**,' and our pattern will be: '**`@app.get("/store/<string:name>")`**,' which means it expects a store name as a parameter in the URL. This name will populate the name parameter in the function.

```python
@app.get("/store/<string:name>")
```

2. To create a function for this endpoint, use the Python keyword '**`def`**' and call it '**`get_store(name)`**.' The function takes one parameter: the '**`name`**' value from the URL. That will execute when the client (Insomnia) makes a **`GET`** request to this route.


```python
def get_store(name):
    
```
3. Next, we will use a for loop to iterate through the store's list or data structure and locate a store with a specific '**`name`**' that matches. By doing so, we verify if the '**`name`**' attribute of the store matches the name parameter from the URL.

```python'
for a store in stores:
        if store["name"] == name:
```

4. When the search locates a store with the specified name, our function will return a JSON response containing the **`items`** related to that store.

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

### **Step 2**: Use the following steps to define an endpoint (HTTP GET Request) for retrieving items within a store based on the store's name:

1. Define a route for an '**`HTTP GET Method`**' using the '**`@app.get`**' decorator. The route includes a variable, '**`<string:name>`**,' for the store's name and the path, '**`/item`**,' for retrieving items within the store.

```python
@app.get("/store/<string:name>/item")
```

2. Use the Python keyword '**`def`**' to define the function for this route. You can name it '**`get_item_in_store(name)`**'. It will execute when the client makes a '**`GET`**' request to this route.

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

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Relaod%20the%20APP%20-%20Flask%20Run%20-1.png">
</p>


## **Step 3**: Use the following steps to test the functionality of your endpoint.
You will begin by creating an endpoint and then testing its functionality.

### **Step 3.1**: Create an endpoint for retrieving a specific store.

1. To create an endpoint for retrieving a specific store, hover over the '**`/store Get all store data`**' endpoint and select the '**Duplicate**' tab on the dropdown. Alternatively, type '**`CTRL + D`**' on your keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Duplicate%20a%20Get%20all%20data%20endpoint.png">
</p>

2. Enter the new title name for this endpoint as '**`/store/<name>`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Rename%20the%20endpoint-%20for%20getting%20a%20specific%20store-12.v1.png">
</p>

3. On the Request Line, keep the HTTP method as it is, '**`GET`**,' and then enter the API URL and the endpoint for retrieving a specific store, '**`GET http://127.0.0.1:5000/store/Kurro Stores`**.' 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20URL%20and%20the%20endpoint%20-1.png">
</p>

4. To retrieve a specific store, click the '**`Send`**' tab. The server will receive the request and return a message in JSON format.

### Results: 
The server responded with a '**`200 OK`**' status code. It included store information, such as the **`items`** available and the **`store name`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20-%20Retrieve%20a%20Specific%20Store%20070823-1.png">
</p>

### **Step 3.2**: Create an endpoint for retrieving a specific store and its items.

1. To create an endpoint for retrieving a specific store with its items, hover over the '**`GET /store/<name>`**' endpoint and select the 'Duplicate' tab on the dropdown. Alternatively, type 'CTRL + D' on your keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Duplicate%20an%20endpoint%20for%20retrieving%20a%20specific%20store.v1.png">
</p>

2. Enter the new title name for this endpoint as '**`/store/<name/item>`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Rename%20the%20endpoint-%20for%20getting%20a%20specific%20store%20and%20its%20items%20-1.v1.png">
</p>

3. On the Request Line, keep the HTTP method as it is, '****``GET``****;' enter the API URL and the endpoint for retrieving a specific store and its items, '**`http://127.0.0.1:5000/store/Kurro Stores/item`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20URL%20and%20the%20endpoint%20-1-%20store%20and%20its%20items%20-1.v2.png">
</p>

4. To retrieve a specific **`store`** and its **`items`**, click the '**Send**' tab. The server will receive the request and return a message in JSON format.

### Results: 
1. Again, the server returned a successful HTTP status code of '**`200 (OK)`**,' containing only the **`items`** from **`Kurro Stores`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20-%20Retrieve%20a%20Specific%20Store%20and%20its%20items%20-1.v2.png">
</p>

2. Likewise, the server returned the **`store`** and its `items` when we accessed the '**`/store Get all store data`**' endpoint.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20Store%20Data%20080823.v1.png">
</p>

# Conclusion

1. Although the two endpoints are similar, the primary goal of this exercise was to show you the various requests you can make with the API.
2. It is advisable to return a dictionary instead of a list, even for a single object, as dictionaries offer more flexibility when you need to expand the code later.
3. To access the complete code for our basic REST API, follow this link: [Complete Code: Basic REST API](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/(J)-Complete-Code-%E2%80%90-Basic-REST-API)  
4. In the upcoming sections, we will explore Docker, the storage platform we will use to migrate our REST API project from a Python list to a database.
5. To learn about Docker, follow this link: [Introduction to Docker ](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Introduction-to-Docker/wiki/Introduction-to-Docker)

### Congratulations on successfully learning how to build a basic REST API!

