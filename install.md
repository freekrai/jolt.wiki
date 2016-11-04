# Install

There are two ways you can install Jolt...

### Composer Install

Install composer in your project:

        curl -s https://getcomposer.org/installer | php

Create a **composer.json** file in your project root:

    {
        "require": {
            "jolt/jolt": "dev-master"
        }
    }

Install via composer:

    php composer.phar install

Add this line to your application’s **index.php** file:

    <?php
    require 'vendor/autoload.php';

### Manual Install

Download and extract the Jolt Framwork into your project directory and require it in your application’s **index.php** file. You’ll also need to register Jolt’s autoloader.

    <?php
    require 'Jolt/Jolt.php';
    \Jolt\Jolt::registerAutoloader();

*   [Download Stable Release](https://github.com/freekrai/jolt/zipball/master) (ZIP)