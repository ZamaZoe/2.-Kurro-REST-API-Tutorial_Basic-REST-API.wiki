# Introduction

Welcome back!

In the previous section, we created our first REST API endpoint. However, we must test it before allowing clients to interact with it to ensure that it functions as intended. This section will teach you how to test your REST API by sending HTTP requests and receiving responses. Here's the code from our last session:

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

### There are two fundamental ways to test the API:  

1. You can use manual exploratory testing.
2. You can use automated tests. 

Exploratory testing allows us to interact with the API and validate its behavior. You would use exploratory testing first, then turn those manual tests into automated ones. This tutorial will only cover exploratory testing. We will use Insomnia, a popular HTTP client with a user-friendly interface, for sending requests and receiving responses.


# Pre-requisite for testing the API
Before testing our REST API using Insomnia, we must install it on our machine. You can get Insomnia from its website ([insomnia.rest](https://insomnia.rest)) and install it based on your device's operating system.


# The Steps to test and interact with the REST API
## **Step 1**: Use the following steps to create a project for this tutorial:

1. Open the Insomnia client.

2. Navigate to the home button, then personal projects, and to **create a new project**, click the plus (**`+`**) sign on the projects tab.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/create%20new%20project-1.png">
</p>

3. You can call this project 'REST API Tutorial.'

## **Step 2**: Use the following steps to create a new Request Collection:

1. Navigate to the far right corner, select the Create tab, and in a dropdown list, select 'Request Collection.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Create%20Request%20Collection-2.png">
</p>

2. You can call this collection '**Stores REST API**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Create%20Request%20Collection-%20Stores%20REST%20API-1.png">
</p>

## **Step 3**: Use the following steps to create your first HTTP request, '**`GET/store`**':

We will begin by making a '**`GET`**' request to the API to align with our first defined endpoint to retrieve the stores. Here's the code for our first endpoint:

```python

# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}
```

Before we make the HTTP requests in the Request Collection, let us first define what makes up a typical HTTP request:

1. **Request Line:** The first line of an HTTP request, which includes the ****HTTP method****, **target URL**, **endpoint**, and **version**, for example, 

```python
 GET http://127.0.0.1:5000/store
```

2. **Request Headers:** Offer additional information about the request context that the server can use to tailor responses.  Some standard headers include:

```
Host: www.api.kurro.com
Content-Type: application/json
Authorization: Bearer <token>
```

3. **Request Body (Optional):** The request body contains additional data, usually sent along with the request. You can use the request body when making requests with methods like **`POST`** or **`PUT`** to send data to the server. The presence or absence of a request body depends on the specific server and the HTTP method used.

## Here are the steps to create your first HTTP request, '**`GET/store`**':

* To make a request, begin by selecting the plus (**`+`**) sign, and in a dropdown list, select the 'HTTP Request' tab. Alternatively, enter '**`CTRL+N`**' from the keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20HTTP%20Request-2.png">
</p>

* Enter the title of your request by double-clicking the 'New Request' tab. Keep the method as **`GET`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20Request%20name%20-2.1.png">
</p>

* You can call this request, '**Get all store data**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20store%20data.png">
</p>

* Enter the Base URL (**`http://127.0.0.1:5000/store`**) and include the endpoint (**`/store`**) we will use for our request.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20Base%20URL.png">
</p>

* Once you are done, make sure that your Flask app is running! If it's not, remember to activate your virtual environment first and then run the app.
</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Flask%20run%20APP-1.png">
</p>

### Note:
The Flask app will run, by default, on port 5000. If you have another (or the same) app already running, you will get an error because the port will be 'busy.' If you encounter an error message, read it carefully and double-check that no other Flask applications are running on the same port.


* Once your Flask app is running, you can hit "Send" on the Insomnia client, and you should see the JSON response coming back from your API!

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Response%20200%20status-1.png">
</p>

### You have completed your first REST API; if you did not encounter any problems and can see the response in JSON format. Now we can continue developing our REST API. Always remember to create new HTTP Requests in Insomnia and test our code as we progress!















***
