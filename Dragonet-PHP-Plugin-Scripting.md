Dragonet also support PHP interface. 
Example script:
```php
<?php
/**
@Name: ExamplePlugin
@Author: Developer's Name
@MainClass: MainClass
*/
class MainClass{
    /*
     * PHPPlugin is a Java class extends PluginAdapter which implements Bukkit's Plugin interface.
    */
    /** @var PHPPlugin plugin */
    private $plugin;

    function onLoad($plugin){
        $this->plugin = $plugin;
    }

    function onEnable(){
        $plugin->getLogger()->info("Plugin enabled! ");
    }

    function onDisable(){
        $plugin->getLogger()->info("Plugin disabled! ");
    }
}
?>
```