# Project directory
The framework assumes the project directory to be in a somewhat strict layout, this is to prevent the project directory from becoming a mess.
As a quick start one could copy the `template` directory from the SmoothPHP directory.

The framework follows the well-known MVC principle

Typically, the project directory looks like this:
* **Controllers** - This is typically where all controllers (and thus PHP code) for your project are located.
* **Model** - This is typically where you keep your PHP data classes (also known as structs or beans).
* **assets** - This is where the framework will look for assets when read through the Assets Register.
  * **images** - `AssetsRegister#getImage()` will look for an image in this folder.
  * **javascript** - `AssetsRegister#addJS()` will look for javascript source file in this folder.
  * **css** - `AssetsRegister#addCSS()` will look for CSS files in this folder.
  * **strings** - The language repository will look for ini files in this folder. (TODO: Link to Localization tutorial)
* **templates** - This is where the framework template engine will look for template files.
* **Website.php** - This is the "manifest" of your project, explaining to the framework what all URLs should resolve to.
 
# Website.php
Typically an empty *Website.php* looks like this:
```
<?php

use SmoothPHP\Framework\Core\Kernel;
use SmoothPHP\Framework\Core\WebPrototype;
use SmoothPHP\Framework\Flow\Routing\RouteDatabase;

class Website extends WebPrototype {
    public function initialize(Kernel $kernel) {
    }
    
    public function registerRoutes(RouteDatabase $routes) {
    }
}
```

There are two key methods to override in *WebPrototype*:
##### initialize(Kernel)
In this method the Kernel is typically configured to enable functionality in the framework which could be considered expensive if they are not used.

For example, if one wishes to enable MySQL support in the framework:
```
$config = $kernel->getConfig();

$config->mysql_enabled = true;
$config->mysql_database = 'myprojectdb';
$config->mysql_user = 'myproject_user';
$config->mysql_password = 'Pa$$w0rd';
```
Kernel#getConfig() returns a reference to the internally used instance of the class, any changes are immediately reflected.
Although changes can be made post-initialization, this is not recommended.

#### registerRoutes(RouteDatabase)
In this method the programmer can specify "routes", which are indexed by the framework to quickly determine which controller has to be invoked based on the URL.

A simple route example would be as follows:
```
$routes->register(array(
    'name' => 'products',
    'path' => '/products',
    'controller' => \MyProject\Controllers\ProductPageController::class,
    'call' => 'showProductsPage'
));
```
This example binds the url `/products` to `ProductPageController#showProductsPage()`. This function will be called if the user browses here.

To clarify what some of the route options do:
* **name** - The internally used route name, used to later on resolve the route for `RouteDatabase#buildPath` or similar functions.
* **path** - The url that this route should bind to. See **Dynamic paths** for more info.
* **controller** - The class name of the controller.
* **call** - The name of the function to be called on the controller class.
* **method** - The HTTP method that this route should bind to. Example options are `GET`/`POST`, but these can also be combined in an array as: `'method' => array('GET', 'POST')`
* **domain** - The hostname this url should bind to. This defaults to a wildcard so that it listens to whatever hostname comes in. Useful if this site is functional on multiple (sub-)domains.
* **content-type** - The class name that is used to wrap the respone from the controller.
* **authentication** - See the Authentication block below.

# Dynamic paths
The path argument of routes has support for some variable or variadic arguments, for example:

#### `'path' => '/forum/topic/%/topic.html'`
In this example the third part of the URL is variable, and the routing will match this is no specific url is matched. This variable is passed to the controller function that is called. (TODO: Add link to controller explanation)

#### `'path' => '/download/...'`
A variadic argument such as this must always be the last part of the URL. This argument accepts a dynamic amount of arguments, which will later be passed to the controller as an array. (Every segment as indicated by the forward slash will be its own array value).

# Authentication
This route option is only used if `Config#authentication_enabled` is set to `true`.
This option can take several different types of arguments, some are:
* `false` - This page does not require any authentication (default value).
* `true` - This page requires the user to be logged in.
* callable - Any callable function, two array arguments will be passed, the current route options and secondly the passed parameters. This function can return false (access denied), true (access allowed) or any class that extends `\SmoothPHP\Framework\Flow\Responses\Response`.
* Permission name or array of permissions - Every listed permission in this argument will be required to access this page.