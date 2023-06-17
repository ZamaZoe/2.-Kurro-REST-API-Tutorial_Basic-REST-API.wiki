# Introduction

Welcome back!

Here, you will learn how to create stores in a REST API. We will continue to expand and develop our current code. 

```python
from flask import Flask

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

# Our first endpoint
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}
```

## Prerequisite for this section
You must have Visual Studio Code and Insomnia client screens placed side by side, as shown in the following screenshot. Always be in the Insomnia client, running requests, testing your app, and ensuring your writing is correct.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Side%20by%20side%20screen%20-2.png" width="1025" height="475">
</p>

## About this task:
* We will receive data in JSON format from a client to create a store. For this tutorial, our client is the Insomnia client, but it could be another Python app, a JavaScript app, some mobile app, a web app, et cetera. 

* We will use the information from the client to create a resource and call this resource (**``/store``**). Our client will send us the store **`name`**, and we will add it to the database (or Python list).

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
* The clients can then make other HTTP requests and include the newly created store.
* We will use an HTTP method **`POST`**, which is applicable when creating resources. 
* To access the JSON body of a request, we will need to import '**`request`**' from '**`flask`**.' Your import list should now look like this:

```python
from flask import Flask, request
```

* Now you can create your endpoint. 

# Here are the steps to create a store endpoint:

## Step 1: Update your code on the Studio Visual Code
1. Import **``request``** from **`flask`**

```python
from flask import Flask, request
```
2. Add the store endpoint (**`/store`**) to your current code  

```python
@app.post("/store") 
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201
```

3. Your code should look similar to the one provided here:   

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


# Our first endpoint
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

# Store endpoint
@app.post("/store") 
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201
```

4. Here, on the **store endpoint**, ****`@app.post("/store")`****, we use '**``request.get_json()``**' to retrieve the JSON content of our request.

```python
request_data = request.get_json()
```
5. Then we create a new dictionary that represents our store. It has a **`name`** and **`items`** (with an empty list).

```python
new_store = {"name": request_data["name"], "items": []}
```
6. Then we append this store to our **`stores`** list.

```python
stores.append(new_store)
```
7. Finally, we return the newly created **`store`**, which has an empty list, but it serves as a **success message** to tell our client (Insomnia) that we have successfully added the store to the REST API.

```python
return new_store, 201
```

## Step 2: Test Your Store Endpoint Using the Insomnia Client
To ensure your store endpoint functions as expected, create and send a new HTTP POST request on the Insomnia client. 

1. On the Request Line, select an HTTP **`POST`** method; enter the base URL and the store endpoint.

``` python
POST http://127.0.0.1/5000/store
```

2. Enter the title for this request; you can call it '**``/Create a new store``**.'

3. On the Request Body, select the JSON tab to enter the data; enter the name and the store name, as shown in the screenshot:

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Request%20Body%202.1.png">
</p>

4. Remember to restart your app on the Visual Studio Code. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Flask%20run%20APP-1.png">
</p>

5. Now you can select the 'Send' tab to make a POST request. 
 
</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Send%20HTTP%20Request.png">
</p>

## Results: 
* Every response has a status code that tells the client whether the server was successful.
* The most common status code is **`200`**, which means '**`OK`**.' That's what Flask returns by default, such as in the **`get_stores()`** function.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/POST%20HTTP%20REQUEST-%20Results-3.1.png" height="450">
</p>

* However, we wanted to return a different status code using Flask; to achieve that, we had to define the code and make it the second output value of an endpoint function.
* In **`create_store()`**, we return the code **`201`**, which means '**`Created`**.'



