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

## About this task:
1. The client (Insomnia) will send us a dynamic URL with the **`store name`** to which they want us to add their new item.
2. They will also include the **`name`** and **`price`** of the new item in the **JSON body**.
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

4. We will append a **`new item`** dictionary to that store's items list, '**`[]`**.'

# How to Obtain Client Data from the REST API
Before you continue, click this link to learn about different methods of accessing client data from a REST API: [Common Ways of Accessing Client Data](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/How-to-Obtain-Client-from-a-REST-API).

Below are the steps to create items within a store using a dynamic URL:

# The Steps to Create Items within a Store
In this task, we will add items to our first store, **Kurro Stores**, which we created earlier. After that, we will create another new store and add more products to that store.
 
## Prerequisites for this task:
To ensure accuracy, have Visual Studio Code and Insomnia client screens open side by side. Always be in the Insomnia client, running requests, testing your app, and verifying your writing.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Pre-requisite%20210923.1.png">
</p>

## Here are the steps for adding items to a store:
### **Step 1:**  Use the following steps to create a dynamic URL route and code the endpoint for creating items within a store:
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

4. Next, let us use a for loop to go through the store's list or data structure and locate a store with a matching name. Here, we verify if the store **`"name"`** attribute matches the **`name`** parameter from the URL.

```python
for store in stores:
        if store["name"] == name:
```

5. If a store with the same **`name`** is present, the function will create a new dictionary containing two keys, **`"name"`** and **`"price"`**, from the request data.

```python
new_item = {"name": request_data["name"], "price": request_data["price"]}
```
6. Then, we append a new item dictionary to the '**` items`**' list of the matching store

```python
store["items"].append(new_item)
```

7. Finally, we send a JSON response with the newly added item dictionary and a '**`201`**' status code to confirm the successful creation of the **`item`**. That marks the end of our function.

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

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Relaod%20the%20APP%20-%20Flask%20Run%20-1.png">
</p>

### **Step 2:** Use the following steps to test the functionality of your endpoint:
To test the functionality of our API endpoint, we will send an HTTP request to the endpoint we created in Step 1 and review the responses. We will use an HTTP **`POST`** method with a dynamic URL to execute this request and include the item's **`name`** and **`price`** in the **JSON body**.

#### Parameters
* **API Endpoint URL**: **`POST`** http://127.0.0.1:5000/store/Kurro2%Stores/item
* **Request Body**: Please enter the item's **`name`** and **`price`** in the **JSON body** field.
* **API Endpoint Title**: **`/store/<string:name>/item Create item in store`**

#### **Step 2.1**: Here are the steps to test the functionality of an endpoint we created in Step 1:
1. To send a new HTTP request in Insomnia, go to the homepage, choose your project (**`REST API Tutorial`**), and click the '**`Request Collection`**' tab.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Request%20Collection%20070923.v2.1.png">
</p>

2. On the '**`Request Collection`**' tab, click the plus sign (**`+)`** next to the '**`Filter tab`**' and select the '**`HTTP Request`**' tab. Alternatively, type '**`Ctrl + N`**' from the keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20HTTP%20Request%20070923.v1.png">
</p>

3. Select an HTTP **`POST`** method on the Request Line, and then enter an API URL in the address field: **`http://127.0.0.1:5000/store/Kurro Stores/item`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20HTTP%20Request%20Select%20Post%20Method%20041023.v1.2.png">
</p>

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20API%20Endpoint%20in%20the%20address%20field%200700923.v2.1.png">
</p>

4. To change the route title of this resource, click on the '**`New Request`**' tab and select **`Rename`** from the drop-down.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20HTTP%20Request%20API%20Title%20070923.v2.1..png">
</p>

5. You can call the route title of this resource '**`/store/<name>/item Create item in store`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20HTTP%20Request%20API%20Title%20-%20Rename%20-070923.v1.png">
</p>

6. Select the **JSON** tab on the **Request Body** and enter the **`name`** and **`price`** of the **item** you want to add to this store.


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20name%20and%20the%20price%20on%20the%20JSON%20Body-070923.v1.png">
</p>

7. Now, you can click the '**`Send`**' tab to make a **`POST`** request to the endpoint URL. The server will receive the request, parse the JSON body, and process the data to create the item.

<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20the%20Send%20Button%20070923.v1.png">

#### Results: 
The server returned an HTTP status code of **`201`**. This code indicates the successful creation of an **`item`**. The response also included information about an added **`item`** in a store.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20for%20creating%20items%20within%20a%20store%20041023.v1.png">
</p>

#### **Step 2.2**: Follow the steps below to create a new store and add items to it:
1. First, let's return to the endpoint we used to create the store in the previous section.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20not%20store-%20endpoint%20080923.v1.png">
</p>

2. On the **Request Body**, select the '**JSON**' tab, enter the store's name, and click the '**`Send`**' tab to execute this request.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20another%20store%200607-1.png">
</p>

#### Results: 
Likewise, the server responded with an HTTP status code of **`201`**, indicating the successful creation of the store.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20another%20store%20-%20Status%20Code%20and%20Message%200607-1.png">
</p>

3. Now that we have added another store, let's go back to the endpoint for creating items in a store.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Endpoint%20for%20Creating%20items%20within%20a%20store%20090923.v1.png">
</p>
 
4. Let's update the URL to **`http://127.0.0.1:5000/store/Kurro Stores 2/item`** and keep the method as **`POST`**. Also, include the item's **`name`** and **`price`** in the **`JSON body`**, then click the '**`Send`**' button to make another HTTP request.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20items%20to%20another%20store%200607-1.png">
</p>

#### Results:
Once again, the server returned an HTTP status code of **`201`** to confirm the successful creation of an **`item`**. The response included additional information, showing the added items within a store.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Add%20items%20to%20another%20store%20-%20Status%20code%20and%20Message%200607-1.png">
</p>

#### **Step 2.3**: To retrieve the list of all the stores, select the '**`/Get all store data`**' endpoint.
1. Finally, we can retrieve all the stores using the **`/store Get all store data`** endpoint. Here, we have a list of all the stores we created along with the items we added to these stores; our first store has two items added to it, while the new store has one.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20Store%20Data%200607%20-2.png">
</p>

2. Our app displays successful interactions with our client, Insomnia.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/VS%20Code%20-%20Status%20Codes%200607-3.png">
</p>

# Here is the code for this section:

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
1. If the client enters a valid store name in the URL, they will not receive a "**`404`, `Store not found`**" error message. The function will terminate when the For loop reaches the "**`return new_item, 201`**" line.
2. If the store does not exist, the for loop will iterate through all the stores and return an error message. Therefore, we don't need **`if/else`** statements to check if the store exists before returning the "**`Store not found`**" message with a **`404`** status code.
3. Furthermore, we still need to address other aspects of design in this API; for example, what happens if the user sends us incorrect data or if two stores have the same name? Numerous errors are likely to occur. However, you will become familiar with those complications as we progress through the tutorial.

### Congratulations! You have successfully learned how to add items to a specific store. The upcoming section will show you how to retrieve a specific store and its products.

To learn how to retrieve a specific store and its items, follow this link: [How to Retrieve a Specific Store and Its Items](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/(I).-How-to-Retrieve-a-Specific-Store-and-its-Items)

