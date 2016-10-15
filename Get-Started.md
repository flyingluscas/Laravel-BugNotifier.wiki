## Install

Via Composer

``` bash
$ composer require flyingluscas/bug-notifier
```

## Usage

## 1. Service Provider
Add the `BugNotifierServiceProvider` under the `providers` section on `config/app.php` file.

``` php
'providers' => [
    // ...
    FlyingLuscas\BugNotifier\BugNotifierServiceProvider::class,
],
```

## 2. Configuration
Run this command in your terminal to publish the configuration file.

``` bash
$ php artisan vendor:publish --provider="FlyingLuscas\BugNotifier\BugNotifierServiceProvider"
```

This command will generate the `config/bugnotifier.php` config file.

Inside the configuration file, you can add the **environments** that BugNotifier should watch for exceptions,
configure a list of **exceptions that should be ignored** and choose the **driver used to send the notifications**.

## 3. Setting up
Ok, now that our service provider is in place and our configuration file is set,
let's set up the BugNotifier to watch for exceptions in our application.

Go to your `app/Exceptions/Handler.php` file, and scroll down to the `report` method, this method is very important,
here you can intercept any exceptions thrown by Laravel, so use the `Notify` **facade** to set it up.

``` php
use FlyingLuscas\BugNotifier\Facades\Notify;

// ...

public function report(Exception $exception)
{
    parent::report($exception);

    Notify::exception($exception);
}
```

And that's it, you are ready to track down every exception thrown by your application and be notified about it.
