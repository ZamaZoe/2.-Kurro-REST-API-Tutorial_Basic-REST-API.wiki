# Introduction
This section will teach you how to create items within a store. 

## Here's how that's going to work:
1. The client (Insomnia) will send us the **`store`** name where they want us to add their **new item**.
2. They will also send us the **`name`** and **`price`** of the new item.
3. We will go through the stores one at a time until we find the correct one (whose name matches what the user gave us).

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
4. We will append a new item dictionary to that store's **`items`**.

## The Ways of Obtaining Client Data 
In a RESTful API, there are multiple ways of receiving client data. The specific approach depends on the requirements and design of the API. [Here are some common ways of receiving client data in a REST API](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/The-Ways-of-Receiving-Client-Data-in-a-REST-API/_edit). 


Previously, we received client data in a JSON body (**Request Body**), which enabled us to create the **[store](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/How-to-Create-Stores-in-a-REST-API)** endpoint. How the client sends their data to us determines how we will code a route for this endpoint. For this request, the client will send us data in two ways: in a **Request Body** and in a **Dynamic URL Parameters**. 

### What does a dynamic URL look like?
#### Here are a couple of examples:

**`/store/Kurro Stores/item`**

**`/store/another-store/item`**

**`/store/a/item`**

In those three URLs, the '**`store name`**' was:

**`Kurro Stores`**

**`another-store`**

**`a`**

Now, we can use Flask to define dynamic endpoints for our routes, and then we can retrieve the value that the client puts in the URL. This allows us to create URLs that make interacting with them more natural. 

For example, it is better to make an item by going to **`POST /store/Kurro Stores/item`** rather than going to **`POST /add-item`** and then passing in the store name in the JSON body. Below are the steps to define the dynamic endpoint for our route:

#  The Steps to Create Items within a Store
Here, we will add items to the store (Kurro Stores) that we hard-coded in the previous section; we will then create another new store and add more products to this new store. 

## Here are the steps for adding items to a store. 

## **Step 1:** Create a route and the function for your endpoint using these steps on your editor:

1. Define a **`POST`** route using the '**`@app.post`**' decorator. Our route pattern will be (**`"/store/<string:name>/item"`**), which means it expects a store name as a parameter in the URL.

```python
@app.post("/store/<string:name>/item")
```

2. Let us create a function for this route, '**`def create_item (name)`**'; this will execute when the client makes a **`POST`** request to this route.

```python
def create_item(name):
```

**Note:**

* This makes it so that the route function will use a name parameter whose value will be what the client puts in that part of the URL.

* The name part of this dynamic URL segment gets passed into the parameter within the function. 

3. Our function will use '**`request_data= request.get_json()`**' to retrieve the incoming JSON data from the request payload. This assumes that the request contains valid JSON data.

```python
request_data = request.get_json()
```

4. Next, we will use a for loop to go through the store's list or data structure and locate a store with a matching name. We verify if the **`"name"`** attribute of the store matches the **`name`** parameter from the URL.

```python
for store in stores:
        if store["name"] == name:
```

5. If a store with the same name is present, it will create a new dictionary containing two keys: **`"name"`** and **`"price"`** from the request data.

```python
new_item = {"name": request_data["name"], "price": request_data["price"]}
```
6. Then, we append a new item dictionary to the '**`items`**' list of the matching store.

```python
store["items"].append(new_item)
```

7. Finally, we will send a JSON response with the newly added item dictionary and a **`201`** status code to confirm the successful creation of the item. That marks the end of our function.

```python
 return new_item, 201
```

8. Suppose, the client or the user sends a URL to us with a store name that does not exist yet; as a precaution, we can include another message that says '**`Store not found.`**' at the end of our function.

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
We will use our route plus an HTTP POST method to create our endpoint. We will then use the URL from the client, the JSON body, and a POST request to create an item. Here are the steps to create items using an HTTP POST request method. 

### Pre-requisite

* Dynamic URL Parameter: **`POST http://127.0.0.1:5000/store/Kurro Stores/item`**

* Request Body: Required.

* Resource: POST/store/<string:name>/item Create item

### Here are the steps to make a POST request to create an item

1. Enter the URL and the Request Body with the name and the price of the item to be added to the Kurro Stores. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20Items%20in%20store%200607-1%20URL%20plus%20Request%20Body.png">
</p>


2. Hit the send and observe the status code

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20Items%20in%20store%20-%20Status%20Code%20and%20Message%200607-1.png">
</p>


3. Create another store that you will use to add new items

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20another%20store%200607-1.png">
</p>

4. Successfully created another store

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20another%20store%20-%20Status%20Code%20and%20Message%200607-1.png">
</p>

5. Add items to the new store you have just created

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20items%20to%20another%20store%200607-1.png">
</p>

6. Observe the success status 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20items%20to%20another%20store%20-%20Status%20code%20and%20Message%200607-1.png">
</p>

7. Get all the store, this will return all the store and the items added to the store. The first store hard coded store will return two stores, and the new store will have one item added to it. 


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20Store%20Data%200607%20-2.png">
</p>



8. Observe also the interaction between your app and the client 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/VS%20Code%20-%20Status%20Codes%200607-3.png">
</p>



