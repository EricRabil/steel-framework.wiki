# Steel 1 Beta 1 Documentation

### _Note: This documentation is for a preview version of Steel - It may not be accurate in the future._

Steel is a lightweight framework which allows for developers to have a drop-in MVC solution.

## Getting Started
To start learning the framework, setup your environment. For this, you’ll want to make sure that you have a web server installed and configurable which has mod_rewrite enabled.

Now, download BackBones and unzip it. Move it to where you would like your Document Root to be. Configure your web server to have your document root like so:

	/path/to/backbones/public

And make sure that only the public directory is accessible. Going to http://localhost should load a page that looks like this:

[[https://github.com/EricRabil/steel-framework/blob/wiki-files/thisissteel.png]]

_If you don’t see this screen, make sure your **Document Root** is properly set._

## Making a page

Making a page for the first time will be a bit tedious, however after doing it for a few times it will become easier.

## Models
First, make your model. For the purposes of the documentation, this will be called ExampleModel.php, however it can be called whatever you want. Put this file in the model directory.

    <?php

    class ExampleModel implements IModel {
        
        public $steel;
        
        public $exampleTitle;
        public $exampleMessage;

        public function __construct(\BackBones\BackBones $steel) {
            $this->steel = $steel;
        }
    
    }

_Copy this code into ExampleModel.php. All of the code you are copying will be explained after you copy it._

IModel is one of the two Model interfaces provided by BackBones and is a good base for models. All Model interfaces MUST extend from IModel. You are welcome to your own Model interfaces.

The _$backbones_ variable is used to give the model, view and controller access to the main BackBones object.

The ___construct_ method is used to initialize _ExampleModel_ and set the _$backbones_ variable.

## Controllers

Now, make your controller. Again, for the purposes of the documentation, this will be called ExampleController.php, however it can be called whatever you want. Put this file in the controllers directory.

    <?php
    
    class ExampleController implements IController {
    
        private $model;
        private $bundle;
    
        public function __construct(\Steel\MVC\MVCBundle $bundle) {
            $this->bundle = $bundle;
            $this->model = $this->bundle->get_model();
        }

        public function main($params) {
            $this->model->exampleTitle = "HEY GUYS!";
            $this->model->exampleMessage = "This is my example!";
        }
    
        public function ex($params){
            $this->model->exampleTitle = "This is my other example";
            $this->model->exampleMessage = "This shows how you can create sub-pages.";
        }

    }

_Copy this code into ExampleController.php. All of the code you are copying will be explained after you copy it._

IController is one of the two Controller interfaces provided by BackBones. The purpose of IController is to provide the __construct and main methods. Any Controller interfaces MUST extend IController.

The ___construct_ method is used to set the MVCBundle, which will be explained later in the documentation. The method then uses the MVCBundle to set the _model_ variable.

The _main_ method is used as a default method when no “function” is provided via the URL. It is not accessible via url. Ex:

`http://localhost/example` Will trigger the main method, but
`http://localhost/example/main` will not, because __construct and main are not accessible.
 
The main method in our example is setting two variables that belong to the ExampleModel class.

The params variable that is being passed to the main method contains anything in the url after the first two levels. For example,

`http://localhost/page/subpage/hey/guys/whats/up`

Will translate to a params variable looking like this:

`Array ( [0] => hey [1] => guys [2] => whats [3] => up )`

The _ex_ method is called when a user goes to http://localhost/example/ex - The URL of sub-pages is determined by their function name. You cannot have multi-dimensional sub-pages (at this time) however you can use the _params_ variable to make a system like this. This feature may be natively adopted at a later time.

## Views
Now, make your controller. Again, for the purposes of the documentation, this will be called _ExampleView.php_, however it can be called whatever you want. Put this file in the views directory.

Views are the UI of the application. They are the only classes that are supposed to display content.

    <?php
    
    class ExampleView implements IView {

        private $bundle;
        private $model;
        private $context = array();

        public function __construct(\Steel\MVC\MVCBundle $bundle) {
            $this->bundle = $bundle;
            $this->model = $this->bundle->get_model();
        }

        public function render() {
            $page = 'example.phtml';
            $this->context['title'] = $this->model->exampleTitle;
            $this->context['body'] = $this->model->exampleMessage;
            extract($this->context);
            require $this::TEMPLATESDIR . '/layout.phtml';
        }
    
    }

_Copy this code into ExampleView.php. All of the code you are copying will be explained after you copy it._

IView is the only View interface provided by Steel. It provides two methods, __construct and render, and one constant, TEMPLATESDIR.

In views, there is a special variable known as the context. The context variable is an array containing data that will be made accessible to the template file.

___construct_ sets the MVCBundle and model for the view.

_render_ is what actually displays content to the user. You can have multiple render functions, allowing you to create something similar to multi-dimensional sub-paging. In ExampleView.php, the render function is doing the following:
* Set the page to be rendered to example.phtml
* Set _context[‘title’]_ to exampleTitle
* Set _context[‘body’]_ to exampleMessage
* Extract all entries in context to variables
* * This basically means that context[‘title’] will become $title
* Render the page
(layout.phtml will include example.phtml)

_TEMPLATESDIR_ is simply a constant string which gives an always-correct path to the templates folder.

## Templates
Templates are the actual (P)HTML files that we insert data into. They basically contain everything except for any dynamic data. If you’re confused by this, you will understand after reading this section.

Make your template file. For the purposes of the documentation, it will be called example.phtml, but you can name it whatever you want to.

    <header>
        <h1><?php echo $title; ?></h1>
    </header>
    <p><?php echo $body; ?></p>

_Copy this code into example.phtml. All of the code you are copying will be explained after you copy it._

In the template file, you have your structure, and then you have the data being inserted. $title and $data came from the context variable, where we extracted it.

Adding your MVC to Steel
Now that you’ve created your example MVC, you need to tell Steel that it exists.
Open the BugSpray class in classes/BugSpray/BugSpray.php and make set_mvc_map look like this (you may have to zoom in:

    <?php
    
    namespace Steel;
    
    class Steel {
    
        private $mvcMap = array();
        private $components;
        private $path;
        public $config;
        
        private $initialized = false;
    
        private function set_mvc_map() {
            $this->mvcMap['index'] = new \Steel\MVC\MVCIdentifier('MVC-INDEX', 'index', 'IndexModel', 'IndexView', 'IndexController', array(), array());
            $this->mvcMap['example'] = new \Steel\MVC\MVCIdentifier('MVC-EXAMPLE', 'example', 'ExampleModel', 'ExampleView', 'ExampleController', array(), array());
        }

_All of the code you are copying will be explained after you copy it._

Let’s break down what’s actually happening here, on line 14. mvcMap is a list of MVCs that are made to be publicly accessible (via URL.) The map takes MVCIdentifiers, which are classes that store information about the MVC. The constructor for MVCIdentifier looks like this:

    public function __construct($uid, $path, $model, $view, $controller, $blockedMethods, $dependencies)

The key ($this->mvcMap[‘example’]) is used to determine the URL. If there was an entry titled $this->mvcMap[‘xyz’] you could access it via http://localhost/xyz

The UID is a unique name for your MVC.

The path is the same as your key (deprecated)

The model is the name of your model file without .php

The view is the name of your view file without .php

The controller is the name of your controller file without .php

_blockedMethods_ is simply an array of methods you want to explicitly block from public access. Note that there is nothing you can do to unblock ___construct_ or _main_ without a patch to MVCBundle (this will not be provided.)

_dependencies_ is an array of files that your MVC relies on. The entries in this array must be fully qualified paths to the files you need (/full/path/to/file.php.)

You’re done!
Now, go over to http://localhost/example and see your creation. Also take a look at
http://localhost/example/ex - did you notice that ex is the same name as your method?

# Class Explanations

## Steel\Steel

The Steel class is the main class, and provides five functions.

The first is **$steel->get_config()**, which simply returns the configuration array. The array is also accessible via $steel->config

The second is **$steel->get_mvc_map()**, which returns the map of all registered MVCIdentifiers

The third is **$steel->get_components()**, which returns all components of the URL path in the form of an array.

The fourth is **$steel->display_error($int, $args = array)**, which will render an error based on the code provided. If the code provided does not match any error, a generic error will be shown. The $args array is specific to the error code.

The fifth is **$steel->get_path()**, which returns the raw (except for being sanitized) path.

## Steel\Settings

The settings class is exactly what is sounds like - It stores all of the settings for Steel and your application. It is accessible via **$steel->config**, which returns an array.

Settings uses multi-dimensional arrays; this is for settings structure and organization.
An example of this is as follows

	Category: General
	Setting: Host
	Variable: $config['general']['host'] 

	Category: General
	Sub-Category: JS Links
	Setting: Local
	Variable: $config[‘general’][‘js_links']['local']

Naming conventions are all lower case, alpha-numeric, and underscores for spaces.
Testing Testing 123 should become testing_testing_123

## Steel\MVCIdentifier

The MVCIdentifier is used to identify an MVC and all of its parts.

Constructor:
    public function __construct($uid, $path, $model, $view, $controller, $forbidden = array('__construct', 'main'), $dependencies = array())

The UID is a unique name for your MVC.

The path is the same as your key (deprecated)

The model is the name of your model file without .php

The view is the name of your view file without .php

The controller is the name of your controller file without .php

blockedMethods is simply an array of methods you want to explicitly block from public access. Note that there is nothing you can do to unblock ___construct_ or _main_ without a patch to MVCBundle (this will not be provided.)

_dependencies_ is an array of files that your MVC relies on. The entries in this array must be fully qualified paths to the files you need (**/full/path/to/file.php**.)

The first function is get_path() which returns the path

The second is get_model_name() which returns the model name

The third is get_view_name() which returns the view name

The fourth is get_controller_name() which returns the controller name

The fifth is get_forbidden_paths() which returns the array of forbidden paths

The sixth is get_uid() which returns the MVC UID

The seventh is get_dependencies() which returns the array of dependencies

## Steel\MVCBundle

The MVCBundle is used to actually interact with and run the MVC.

Constructor: 
    public function __construct(\Steel\Steel $steel, \Steel\MVC\MVCIdentifier $mvcidentifier)

The **$steel** variable is simply the Steel object, and $mvcidentifier is an instance of MVCIdentifier.
There are two ways to initialize the MVCBundle: calling _init()_ or _runMVC()_

init() will simply create the model, view, and controller classes. This is only called due to special circumstances (by default)

runMVC() will fully execute, including render, the MVC. This is called by default.

There are seven other methods in the class.

The first is get_mvc_identifier() which will return a MVCIdentifier object.

The second is set_mvc_identifier($arg) which will set the MVCIdentifier, but only if the bundle has not been initialized yet.

The third is is_initialized() which can be used to see whether or not the bundle has been run/initialized yet.

The fourth is get_model() which will return the instantiated model object (or false if it is not set)

The fifth is get_view() which will return the instantiated view object (or false if it is not set)

The sixth is get_controller() which will return the instantiated controller object (or false if it is not set)

The seventh is throw_error($int) which can be used by the MVC to display an error. The MVC should not use a custom error solution.

Modifying existing templates and MVCs

Make sure that you modify the existing templates and MVCs that come with Steel so that they meet your needs. They are in a demo state out-of-the-box and must be actually created by you. Steel is only a framework.