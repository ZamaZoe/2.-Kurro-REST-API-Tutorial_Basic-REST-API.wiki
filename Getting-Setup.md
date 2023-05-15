# Introduction
Welcome back

Before we can begin the setup for building our REST API project in an IDE, we must create a virtual environment. Virtual environments are essential when developing REST APIs, as they offer the following significant benefits: 

1. **Isolation**: A virtual environment allows you to create an isolated environment with its own set of dependencies and packages, such as Flask or Django. This means that the libraries and packages used by your REST API project will not interfere with other projects or the global Python installation on your machine. This can help avoid conflicts and ensure your code runs consistently across different machines.
2. **Reproducibility:** Using a virtual environment, you can ensure your project can be easily reproduced on different machines by installing the same dependencies and packages.
3. **Dependency management:** A virtual environment makes managing dependencies for your REST API project easy. You can easily install, update, or remove packages and libraries without affecting other projects or the global Python installation on your machine.
4. **Testing:** Creating a virtual environment for your REST API project makes setting up and running automated tests in a controlled environment easy. This can help ensure that your code works as expected and that any changes or updates you make do not introduce unexpected bugs or errors.

# Getting Setup
To complete the setup, please follow the steps outlined below; this tutorial uses Visual Studio Code IDE, but you may use an IDE of your preference.

## Step 1: Create a virtual environment and activate it
### 1.1 Here are the steps to create a virtual environment.  
1. Create a project folder; you may name this folder "**Stores_REST_API**."
2. Open the Visual Studio Code, and open your project folder.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/open%20folder.png"  width="1050" height="425">
</p>

3. Navigate to the menu bar, select the "**Terminal**" option, and select "**New Terminal**." 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Open%20The%20new%20Terminal-1.png">
</p>

4. From the command terminal, run this code: **`python -m venv .api_env`** 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Coomand%20Terminal-1.png" width="1050" height="425">
</p>


**Note:** **`.api_env`** is the name of the environment folder; you may change this name to any name you prefer. 

5. You should see a virtual environment folder inside your project folder.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Virtual%20Enviroment%20Folder-1.png">
</p>

 
### 1.2 Here are the steps to activate a virtual environment.
1. To activate a virtual environment, run this command: **`python3.10 -m venv .api_env source. venv/bin/activate.`**

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Activatinng%20the%20virtual%20enviroment%20-%201.png" width="1050" height="425">
</p>

2. Delete the current command terminal; navigate to the menu bar and select the "**View**" option.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Delete%20the%20current%20command%20terminal%20-1.png" width="1050"height="425">
</p>

3. From the "**view**" option, select the "**Command Palette**" option; select the "**Python Interpreter**" option. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20command%20Palette%20-1.png" width="1050" height="425">
</p>


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20Python%20Interpeter-1.png" width="1050" height="425">
</p>

4. From the "**Python Interpreter**" option, select an interpreter with a path to the virtual environment.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20Python%20Interpeter-%20path%20with%20virtual%20enviroment-1.png">
</p>

5. Navigate to the menu bar, select the "**Terminal**" option, and select "**New Terminal**."


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Open%20The%20new%20Terminal-1.png">
</p>


6. The terminal will display and show the activated virtual environment; you may proceed and install the requirements to build the REST API. 


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Created%20Virtual%20Enviroment%20Command%20Terminal-1.png">
</p>


### 1.3 Here are the steps to activate a virtual environment on Windows OS.
1. Change the current directory to a virtual environment folder by running this command: **``cd .api_env``**
2. To verify the files inside the virtual environment folder, run this command: **`ls`**
3. Change the directory to "Scripts," and run this command: **`cd Scripts`**
4. Copy the Scripts path and navigate to the menu bar and select the "**view**" option; select the "**command palette**" option, then select "****Preferences: Open Work Space****." 
5. Hover over the icons on the top right; select "**open Settings (JSON)**" and run this command: "python.pythonPath": "insert the link copied from the Scripts path\\," see this example: "**python.pythonPath": "C:\\Stores_REST_API\\.api_venv\\Scripts\\python**"
6. Save and close this window and delete the current command terminal.
7. Navigate to the menu bar, select the "****view option****," select "**command palette**," select "****python interpreter****," and select the interpreter with the path to a virtual environment. 
8. Navigate to the menu bar, select the "**Terminal" option**, and select the "**New terminal**."
9. This terminal will show an activated virtual environment; you may proceed and install the requirements for building the REST API. 

### 1.4 Here is a short video showing how to create and activate a virtual environment: 

https://user-images.githubusercontent.com/105212105/236959327-5a55b2e0-2793-4a21-8098-217d405b49a4.mp4

## Step 2: Install Flask.
* To install the required packages for building a REST API, run the following command:
 
````python
pip install Flask
````

* The installation process will take a few seconds to finish, and when completed, you should have Flask installed inside the virtual environment. And you should be able to see inside lib various packages such as Flask and Jinja2, et cetera.

## Step 3: Create a file for the Flask app (you can name it app.py); create the Flask app.
### Here are the steps to create a file for the Flask app: 
* To create a file for the Flask app, click on the project folder, select the '**New File**' option, and name the file **`app.py`**.
* To create the Flask app, type the following code into the IDE.
```python
from flask import Flask
app = Flask(__name__)
```

## Step 4: Use the Flask Command-Line Interface (CLI) to start the app and launch it
* To run the app, run the following command: **`flask run`**.
* When you launch the app, you won't notice any output yet; since this is part of the initial setup.
* We have finished our setup, so it's time to build our first API endpoint in the section ahead. 


### Here is the short video showing the setup for our REST API project.

https://user-images.githubusercontent.com/105212105/236961307-2cee5222-95ba-4c95-816e-8f4d84baf870.mp4








