# Introduction
Welcome back

Let us begin the setup by creating a virtual environment for our project. Virtual environments are essential for REST API development, providing various benefits:

1. **Isolation**: A virtual environment allows you to create an isolated environment with its own set of dependencies and packages, such as Flask or Django. That means the libraries and packages used by your REST API project will not interfere with other projects or the global Python installation on your machine. That can help avoid conflicts and ensure your code runs consistently across different machines.
2. **Reproducibility:** Using a virtual environment ensures swift reproduction of your project by installing the same dependencies and packages on different machines.
3. **Dependency management:** A virtual environment makes managing dependencies for your REST API project easy. You can easily install, update, or remove packages and libraries without affecting other projects or the global Python installation on your machine.
4. **Testing:** Creating a virtual environment for your REST API project makes setting up and running automated tests in a controlled environment easy. That can help ensure that your code works as expected and that any changes or updates you make do not introduce unexpected bugs or errors.

***

# Getting Setup
To complete the setup, please follow here the outlined steps; this tutorial uses Visual Studio Code IDE, but you may use an IDE of your preference.

## Step 1: Create a virtual environment and activate it
### 1.1 Here are the steps to create a virtual environment for our REST API project.
1. Create a project folder; you may name this folder "**Stores_REST_API**."
2. Open the Visual Studio Code, and open your project folder.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Open%20Folder-2.1.png">
</p>

3. Open a command terminal or PowerShell; Navigate to the menu bar, select the "**Terminal**" option, and select "**New Terminal**." 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Open%20The%20new%20Terminal2.1.png">
</p>

4. From the command terminal, run this code: **`python3.10 -m venv .api_env`**, For Windows users, run **`python -m venv .api_env`**. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Comand%20Terminal-2.1-%20run%20this%20code2.1.png">
</p>

5. This command will initialize a new virtual environment in a directory called "**`.api_env`**" (relative to your current location). It will create a virtual environment with isolated Python installation and libraries. 


</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Created%20Virtual%20Enviroment%20Folder.png">
</p>


**Note:** 
* The "**`venv`**" in Python is a built-in module that allows you to create and manage virtual environments. 
* **`.api_env`** is the name of the environment folder; you may change this name to any name you prefer.

 
### 1.2 Here are the steps to activate a virtual environment.
1. Open a command terminal.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Open%20The%20new%20Terminal2.1.png">
</p>

2. Change the current directory to a virtual environment directory we created in step 1.1; For this tutorial, our directory is ".api_venv".

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Change%20the%20current%20directory%20.api_env-2.1.png">
</p>

3. Activate the virtual environment by running the activation script; **`source .api_venv/bin/activate`** .

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Activatinng%20the%20virtual%20enviroment-2.1.png">
</p>

****Note:****
The command for activating the virtual environment depends on the shell you are using. 

* If you are using Bash, you can run:

```python
source venv/bin/activate
```

* If you are using a different shell, such as Zsh, you can run:

```python
source venv/bin/activate.zsh
```

* If you are using windows, you can run: 

```python
.\ap_venv\Scripts\activate
```

* The activate script initializes the virtual environment and modifies your shell's environment variables to use the Python interpreter and libraries within the virtual environment.

4. Delete the current command terminal. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Delete%20the%20current%20command%20terminal-2.1.png">
</p>

6. Navigate to the menu bar and select the "**View**" option; and then select the "**Command Palette**" option; follwoed by the "**Python Interpreter**" option.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/New%20command%20Palette%20-2.1.png">
</p>

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20Python%20Interpeter-2.1.png">
</p>

7. After you have selected the "**Python Interpreter**" option, select an interpreter with a path to the virtual environment. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Select%20Python%20Interpeter-%20path%20with%20virtual%20enviroment-2.1.png">
</p>

8. Navigate to the menu bar, select the "**Terminal**" option, and select "**New Terminal**."

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Open%20The%20new%20Terminal2.1.png">
</p>

9. you should see the virtual environment's name in your terminal prompt, indicating that the environment is active. For example, you should see (.api_venv) in front of your prompt.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Created%20Virtual%20Enviroment%20Command%20Terminal-2.1.png">
</p>

**Note:** If you continue to encounter problems activating a virtual enviroment; please follow this link [Creating and Activating a Virtual Environment for Windows OS](https://github.com/ZamaZoe/kurro-developer-portal/wiki/API---Overview)


### 1.3 Here is a short video showing how to create and activate a virtual environment: 

https://user-images.githubusercontent.com/105212105/236959327-5a55b2e0-2793-4a21-8098-217d405b49a4.mp4



***

## Step 2: Install Flask.
* To install the required packages for building a REST API, run the following command:

````python
pip install Flask
````

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/step2-%20pip%20install%20flask-1.png">
</p>
 

* The installation process will take a few seconds to finish, and when completed, you should have Flask installed inside the virtual environment. And you should be able to see inside lib various packages such as Flask and Jinja2, et cetera.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/step2-%20pip%20install%20flask-%20Python%20packages-1.png">
</p>



***

## Step 3: Create a file for the Flask app (you can name it app.py); create the Flask app.
### Here are the steps to create a file for the Flask app: 
* To create a file for the Flask app, click on the project folder, select the '**New File**' option, and name the file **`app.py`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Step3-%20Create%20a%20new%20file.1-1.png">
</p>

* To create the Flask app, write the following code into the IDE, and then save.

```python
from flask import Flask
app = Flask(__name__)
```

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Step3-%20Create%20a%20new%20file.1-write%20the%20code-1.png">
</p>


***


## Step 4: Use the Flask Command-Line Interface (CLI) to start the app and launch it

* To run the app, run the following command: **`flask run`**.
</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/step4%20-%20flask%20run-%20404%20not%20found-1.png">
</p>

* When you launch the app, you won't notice any output yet; since this is part of the initial setup.
* We have finished our setup, so it's time to build our first API endpoint in the section ahead. 


### Here is the short video showing the setup for our REST API project.

https://user-images.githubusercontent.com/105212105/236961307-2cee5222-95ba-4c95-816e-8f4d84baf870.mp4


