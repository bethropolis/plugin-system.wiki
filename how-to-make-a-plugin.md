
# Making a plugin

The plugins created for the plugin system are hook and event based.


> you can make a single-file plugin or a multi-file plugin.

## Multi-file plugin

A multi-file plugin is a plugin that contains multiple files and meant for complex apps and functionalities.
To create a plugin using your plugin system, you can follow these steps:

1. Install the plugin system by running the following command in your project directory: `composer require bethropolis/plugin-system` .
2. Create a new directory for your plugin inside the plugins directory of your project.
3. Create a new PHP file inside your plugin directory and define a class for your plugin.
4. Extend the `Plugin` class provided by the plugin system.
5. Implement the `initialize` method in your plugin class. This method will be called when your plugin is loaded.
6. Inside the `initialize` method, link your plugin to a hook using the `linkHook` method.
7. Implement the callback function for your hook.
8. Save your plugin file and run your application. Your plugin should now be loaded and linked to the hook.

Here is an example of a plugin class that links to a hook:

```php
<?php

use Bethropolis\PluginSystem\Plugin;

class Load extends Plugin
{
    public function initialize()
    {
        $this->linkHook('my_hook', array($this, 'myCallback'));
    }

    public function myCallback($name = [])
    {
        $name = array_shift($name);
        return "Hello, $name!";
    }
}
```

In this example, the `MyPlugin` class extends the `Plugin` class provided by the plugin system. The `initialize` method links the plugin to a hook named `my_hook` and specifies the `myCallback` method as the callback function for the hook. The `myCallback` method takes an optional argument `$name` and returns a greeting message that includes the name.

To trigger the hook and execute your plugin, you can use the `executeHook` method provided by the plugin system. Here is an example:



## Single file plugin


In a single file plugin is basically the same above but in a single file and  the format is simpler.

##### rules:
- a plugin must have a class name that is equal to the file name eg `ExamplePlugin.php`
- the class must extend `\Bethropolis\PluginSystem\Plugin`
- the class must have a public function `initialize()`

<br/>

```php
<?php
# /plugins/ExamplePlugin.php

class ExamplePlugin extends \Bethropolis\PluginSystem\Plugin
{

    public function initialize()
    {
        $this->linkHook('my_hook', array($this, 'myCallback'));
    }

    public function myCallback($name = [])
    {
        $name = array_shift($name);
        return "hello, {$name}!";
    }
}
```
<br/>


In the above example the class `ExamplePlugin` extends the `\Bethropolis\PluginSystem\Plugin` class.The class has a function `initialize()` which will be called when plugins are loaded.The `linkHook('my_hook', array($this, 'myCallback'))` function is used to link a plugin function to a hook.
<br/>




## running above plugins dynamically

```php
<?php

use Bethropolis\PluginSystem\System;

// load plugins from the plugins directory
System::loadPlugins(__DIR__ . "/examples/");


// Trigger the hook
$result = System::executeHook('my_hook',null, 'John');

echo $result; // Output: Hello, John!
```


I hope this helps you create your own plugin using your plugin system. Let me know if you have any further questions!