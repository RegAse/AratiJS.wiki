# AratiJS
Welcome to the AratiJS Docs!


# Installation
#### 1. Download AratiJS
https://raw.githubusercontent.com/RegAse/AratiJS/master/arati.js

#### 2. Include
    <script src="arati.js" type="text/javascript"></script>
#### 3. Setup enviroment (optional)
Now that you have added AratiJS to your site you probably want to setup folders  
for things such as controllers and views.  
**Go ahead and create folders called 'views' and 'controllers'**
#### 4. Congratulations you are done!

# Getting Started
Now that you are done installing you can get started using AratiJS.  
First create a javascript file that will contain your routes, configuration and other code.   
I will create a file named app.js and add some code.   
**app.js**

    // Activate dev mode to disable caching on controller files
    Arati.devMode = true;
    
    // Set the router
    var router = new Router();
    Arati.setRouter(router);

    // Register routes
    router.registerRoute("/", "HomeController", "views/home.html", "HomeController");
    
    // Then finally run the router
    router.start();
##### Create a index.html
Now create the index.html which should look something like this

    <!DOCTYPE html>
    <html>
    <head>
    	<meta charset="UTF-8">
    	<title>Arati Example</title>
    </head>
    <body>
    	<div render-view>
    		<!-- MAIN CONTENT -->
    	</div>
    	<script src="js/arati.js" type="text/javascript"></script>
    	<script src="js/app.js" type="text/javascript"></script>
    </body>
    </html>
The route you created in app.js will use the index page as a layout and will throw the view   
inside the element with the render-view attribute

##### Create a Controller
Next we will create a HomeController.js file here: controllers/HomeController.js   
**controllers/HomeController.js**
    
    function HomeController() {
        this.message = "Hello World!";
    }
    // Create an instance of HomeController
    var HomeController = new HomeController();
##### Create a View
And finnaly we will create a view file  
**views/home.html**

    <h2> {{ message }} </h2>
    <p> some random text </p>

##### And your done!
now you can go ahead and navigate to "{{ your site address }}/#/"   
make sure to have /#/ otherwise nothing will work.

##### **WARNING: There are code examples in the docs that have not been implemented yet or unfinished in some way.**