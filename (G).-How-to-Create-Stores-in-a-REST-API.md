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

## About this task:
1. To create a store, we will first receive data in JSON format from a client. For this tutorial, our client is the insomnia client, but it could be another Python app, a JavaScript app, a mobile app, a web app, etc.

2. The client will provide us with the '**store name**,' and we will add it to the database (a Python list), as shown below. We will use this information from the client to create a resource and call this resource (**``/store``**).

```python
# Here's our Python list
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

3. The clients can then make other HTTP requests and include the newly created store.
4. We will apply the HTTP method **`POST`** when creating this resource.
5. To access the JSON body of a request, we must import '**`request`**' from '**` flask`**.' Your import list should now look like this:

```python
from flask import Flask, request
```

# The Steps to Create a Store in a REST API
Here, we will add a new store to the API using information received from the client (Insomnia).

## Pre-requisite for this section
You must have Visual Studio Code and Insomnia client screens placed side by side, as shown in the following screenshot. Always be in the Insomnia client, running requests, testing your app, and ensuring your writing is correct.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Pre-requisite%20210923.1.png">
</p>

## Here are the steps to create a store endpoint:

### **Step 1**: Use the following steps to create a route and code your store endpoint:

1. Import **``request``** from **`flask`**

```python
from flask import Flask, request
```

2. Use the **`@app.post`** decorator to define a route that handles `POST` requests at the '**`"/store"`**' path. Our route pattern will be **`@app.post("/store")`**.

```python
@app.post("/store")
```

3. To create a function for this endpoint, use the Python keyword '**`def`**' and name it '**`create_store`**.' This function is associated with the '**`@app.post("/store")`**' decorator, and it will execute when the clients make a **`POST`** request to this route.

```python
def create_store():
```

4. To retrieve the incoming JSON data from the request payload, use '**`request_data= request.get_json()`**.' That also assumes that the request contains valid JSON data.

```python
request_data = request.get_json()
```

5. Next, we will create a new dictionary representing our new store; it will include a **`name`** field (taken from the JSON payload), which will also initialize an empty list for the "**`items`**" field. Then, we will store our new store in a variable called '**`new-store`**.' 

```python
new_store = {"name": request_data["name"], "items": []}
```

5. Then, we append this store to our **`stores`** list.

```python'
 stores.append(new_store)
```

6. After creating the '**`store`**', we will send a JSON response. This response includes the newly created store, along with an empty list'**`[]`**.' To confirm the successful creation of the store, we also include a '**`201`**' status code. That marks the end of our function.

```python
return new_store, 201
```

7. Here's the code for this endpoint:

```python
@app.post("/store") 
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201
```

8. Your code should look similar to the one provided here:   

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

9. We will now use the Insomnia client to test and ensure our endpoint functions as expected by creating and sending a new HTTP **`POST`** request. 
10. Remember to restart your app before moving forward with the next step.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Relaod%20the%20APP%20-%20Flask%20Run%20-1.png">
</p>

### Step 2: Use the following steps to test the functionality of your endpoint:
To test the functionality of our API endpoint, we will send an HTTP request to the endpoint we created in Step 1 and review the responses. We will use an HTTP **`POST`** method with our route **`("/store")`** to execute this request and include the store **`name`** in the JSON body. 

#### Paremeters:
1. API Endpoint URL: **`POST`** http://127.0.0.1:5000/store.
2. Request Body: Please include the store **`name`** on the JSON body tab.
3. API Endpoint Title (Resource name): **`/store Create a new store`**.

#### Here are the steps to test the functionality of an endpoint we created in Step 1:
1. To make a new HTTP request on the Insomnia client, navigate to the Request Collection, click the plus sign, and select the '**` HTTP Request`**' tab. Alternatively, type '**`Ctrl+N`**' from the keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Request%20Collection%20070923.v2.1.png">
</p>

2. On the '**`Request Collection`**' tab, click the plus sign (**`+)`** next to the '**`Filter tab`**' and select the '**`HTTP Request`**' tab. Alternatively, type '**`Ctrl + N`**' from the keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20HTTP%20Request%20070923.v1.png">
</p>

3. Select an HTTP **`POST`** method on the Request Line, and then enter an API URL in the address field: **` POST http://127.0.0.1:5000/store`**. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/select%20an%20HTTP%20Method%20POST%20and%20enter%20our%20Dynamic%20URL%20for%20creating%20items-1.png">
</p>

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20POST%20and%20enter%20the%20Base%20URL%20080923-1.png">
</p>

4. To change the route title of this resource, click on the '**`New Request`**' tab and select **`Rename`** from the drop-down.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/To%20enter%20the%20tittle%20name%20-%20select%20rename%20080923.png">
</p>

5. Change the route title of this resource to  '**`/store Create new store`**.' 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/To%20enter%20the%20tittle%20name%20-%20select%20rename%20080923-.2.png">
</p>

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/To%20enter%20the%20tittle%20name%20-%20select%20rename%20080923-.2.2.png">
</p>

6. Select the JSON tab on the Request Body and enter the name of the store you'd like to create.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Request%20Body%20090923%20-%20Store's%20name%20%20.png">
</p>

7. Now, you can click the '**` Send`**' tab to make a **`POST`** request to the endpoint URL. The server will receive the request, parse the JSON body, and process the data to create a new store.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Send%20New%20POST%20Request%20%202806-1.png">
</p>

#### Results: 
1. Our API returned a newly created store with an empty list '**`[]`**' and a status code of **`201`**, which means created.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20POST%20Request%20%20plus%20Status%20Code%20201%20-%202806%20-1.2.png">
</p>

2. Select the '**`/store. Get all store data`**' endpoint and click the send button to retrieve all the stores created in this API.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Results%20-%20How%20to%20Create%20080923.png">
</p>

3. Once again, the API returned two created stores: the one we have already hard-coded in our Python list and the new one we have just created.

# Conclusion: 
1. Every response has a status code that tells the client whether the server was successful.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/HTTP%20POST%20RESULTs%20280623.4.2.png">
</p>

2. The most common status code is **`200`**, which means **`OK`**. Flask typically returns the same status code by default. If you look at the above screenshot, you will notice that the **`get_stores()`** function from the first endpoint we created returns the same **`200`** (**`OK`**) status code.

3. Since we wanted the app to display a unique status code, we used Flask to redefine our code, and we made it the second output of an endpoint function.

4. Therefore, our function for this endpoint, '**def create_store()**:', returned a customized response success message with a status code of **201 (OK)**, which signifies 'Created'.

5. If we restart our app and make another **`GET`** HTTP request, the store we created won't appear because Python lists don't persist between app runs. They just get deleted because they live only in memory.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20Store%20Data%20090923-%20with%20all%20stores.png">
</p>

6. We will use a database in the upcoming sections, as it offers significant advantages over a Python list.

7. Now that we know how to create **`stores`** in a REST API, let’s move forward and learn how to create **`items`** in each store. 

#### Here's the link to the next section of the tutorial:[How to Create Items within a Store](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/(H).-How-to-Create-Items-in-Each-Store)



