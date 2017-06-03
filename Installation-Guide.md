To start using "422 Hopper", you'll need to acquire the code. Here's how:

# Getting Started

1. [Sign up on Github](https://github.com/join)
1. [Set up Git](https://help.github.com/articles/set-up-git/)

# How to Install:

## There are two ways to install based on knowledge level:

### What you will need for a non-coder users:

1. After Git has been installed, navigate to a local folder you would like to store the application (~ 24 MB).
1. If you have the Clarifai credentials, navigate to the [install executable](https://github.com/tjlagrow/CIS-422-Group-Project-2/blob/master/install.sh) and add the executable to the local file location.
    1. If not, navigate to the [install_without_credentials executable](https://github.com/tjlagrow/CIS-422-Group-Project-2/blob/master/install_without_credentials.sh) and add the executable to the local file location to download the correct envirnment.
1. To make sure the file will execute, run the command on terminal:
```
chmod +x install.sh
```
4. The file will clone the Git Repository, the necessary packages, and start the flask app!
5. If a web browser does not open, navigate to http://localhost:5000 in your web browser to try it out!
6. Go to [User wiki](https://github.com/tjlagrow/CIS-422-Group-Project-2/wiki/User) if you need help navigating the application.

(Note: the install script requires Ubuntu, Mint or any Linux system that supports apt-get, Python)

### What you will need for a knowledgeable users:
- Python2.7
- JavaScript

## How to install Python
https://www.python.org/downloads/
- Depending on your computer, this may come pre-installed.

## How to get Clarifai ID and Key
https://developer.clarifai.com/signup/

## How to install the Clarifai Client and Configure Your credentials
https://clarifai-python.readthedocs.io/en/v2.0.21/install/

## How to get the Spoonacular API key from Mashape
Go to https://market.mashape.com/spoonacular/ and follow the instructions to sign up
    - WARNING! You'll need to put in a credit card

## How to Clone our Repo
```
git clone https://github.com/tjlagrow/CIS-422-Group-Project-2.git
```

## After Meeting Requirements, Run the App!
```
cd CIS-422-Group-Project-2/flask-file-uploader-master/
python flask_app.py
```
Then go to http://localhost:5000 in your web browser to try it out!