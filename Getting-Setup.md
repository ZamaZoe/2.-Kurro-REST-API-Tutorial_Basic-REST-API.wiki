# Introduction
Welcome back

Before we begin with the set-up for building our REST API in an IDE, we must create a virtual environment. Virtual environments are essential when developing REST APIs, as they offer the following important reasons: 

1. **Isolation**: A virtual environment allows you to create an isolated environment with its own set of dependencies and packages, such as Flask or Django. This means that the libraries and packages used by your REST API project will not interfere with other projects or the global Python installation on your machine. This can help avoid conflicts and ensure your code runs consistently across different machines.
2. **Reproducibility:** Using a virtual environment, you can ensure your project can be easily reproduced on different machines by installing the same dependencies and packages.
3. **Dependency management:** A virtual environment makes managing dependencies for your REST API project easy. You can easily install, update, or remove packages and libraries without affecting other projects or the global Python installation on your machine.
4. **Testing:** Creating a virtual environment for your REST API project makes setting up and running automated tests in a controlled environment easy. This can help ensure that your code works as expected and that any changes or updates you make do not introduce unexpected bugs or errors.

# Getting Setup
## Step 1: Create a virtual environment and activate it
Here are the steps to create a virtual environment:
  
1. Create a project folder.
2. Open the Visual Studio Code; open your project folder.

* Activate the **`.vscode`** Folder inside the project folder. 
3. To activate the virtual environment, open the IDE terminal and run the following command:


```python
python3.10 -m venv .venv source .venv/bin/activate
```

</p align="center">
</video src="https://www.youtube.com/watch?v=Px8OhWlSIsk">
</p>

4. This will create a virtual environment folder inside the project folder.
5. Delete the current IDE and select a new Python interpreter (with **`venv`**). 
6. Select a new terminal; this will return the virtual environment terminal. 

## Step 2: Install Flask
* To install the required packages for building a REST API, run the following command:

```python
pip install Flask
```
* The installation process will take a few seconds to finish, and when completed, you should have Flask installed inside the virtual environment. And you should be able to see inside lib various packages such as Flask and Jinja2, et cetera.

## Step 3: Create a file for the Flask app (you can name it app.py); create the Flask app
Here are the steps to create a file for the Flask app: 

* To create a file for the Flask app, click on the project folder, select the 'New File' option, and name the file "app.py."
* To create the Flask app, type the following code into the IDE:

```python
from flask import Flask
app = Flask(__name__)
```

## Step 4: Use the Flask Command-Line Interface (CLI) to start the app and launch it

* To run the app, run the following command, **`flask run`**
* When you launch the app, you won't notice any output yet; since this is part of the initial setup.
* We have finished our setup, so it's time to build our first API endpoint in the section ahead.


Youtube Video

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/Px8OhWlSIsk?start=93" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

