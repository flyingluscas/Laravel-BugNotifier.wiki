Since the version **2.x** of BugNotifier, it's possible to **create custom notification drivers**, see the steps below to create your own driver.

## 1. Configuration

The first step to create a driver is the configuration of it, you should add your driver's configurations on the `config/bugnotifier.php` config file, example:

``` php
// config/bugnotifier.php

// Telling the Bugnotifier to use my custom driver for notifications

'driver' => 'my_custom_driver',

// ...

// Definig the custom driver options

'my_custom_driver' => [
    'driver' => App\My\Custom\Driver::class,
],
```


The only mandatory configuration is the **driver**, you should pass the namespace to your driver class, but you can add as many as you need, this options will be available on your driver class.

## 2. The Driver

Ok, now we need to create a new `class` for our custom driver.

The driver's class should implement the `FlyingLuscas\BugNotifier\Drivers\DriverInterface`, you also can extend the `FlyingLuscas\BugNotifier\Drivers\Driver` base class, this base class will help you get the configurations of your custom driver, but is optional.

See a full example of a custom driver class:

``` php
use FlyingLuscas\BugNotifier\Drivers\Driver;
use FlyingLuscas\BugNotifier\Drivers\DriverInterface;

class MyCustomDriver implements DriverInterface
{   
    /**
     * Handle the notification message.
     *
     * @param \FlyingLuscas\BugNotifier\Message $message
     *
     * @return void
     */
    public function handle($message)
    {
        // ...
    }
}
```

The driver class should have a `handle` method, this method will fire the notifications, this receive an instance of `FlyingLuscas\BugNotifier\Message`, from this message class you can retrieve the **title** and **body** of the notification, just by using the methods `getTitle` and `getBody`.

Ok, that's basically it, now you have your own custom driver to send the nofitications :D