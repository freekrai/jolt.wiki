This page is kind of a blog, but more a collection of random posts about Jolt.

## Introducing Route Groups
#### Released at **September 12,2014**

One feature request that's been coming in lately is the ability to have route groups, this is now possible.

Unlike how you normally define a route, you would know define it inside an array, so you would use the following structure:

    $app->route_group('/prefix', array(
        array(
            'path'=>/option',
            'method'=>'get', // or post or route
            'code' => function() use ($app){
                // what does this route do?
            }
        ),
        array(
            'path'=>'/something',
            'method'=>'get', // or post or route
            'code' => function() use ($app){
                // what does this route do?
            }
        ),
    ));

All routes defined inside the route group would then get prepended with the first route, so in the above structure, we would get:

    /prefix
    /prefix/option
    /prefix/something

Here's a working example:

    $app->route_group('/book',array(
        array(
            'path'=>'', 
            'method'=>'get',
            'code'=>function() use ($app){
                // this is the root /book route
            }
        ),
        array(
            'path'=>'/first', 
            'method'=>'get',
            'code'=>function() use ($app){
                echo 'Hi!';
            }
        ),
        array(
            'path'=>'/second',
            'method'=>'get',
            'code'=>function() use ($app){
                echo 'Hi!';
            }
        )
    ));

This is handy for grouping related routes in one place, and making your code more readable.

---

## Jolt Framework Skeleton for Rapid Development

#### Released at **August 13,2014**

After launching a ton of Jolt Framework applications, I grew tired of re-configuring the same filesystem structure, the same libraries, and the same boilerplate code time and time again. No more.

Now, you can quickly install and configure a Jolt Framework skeleton application with Composer. The skeleton application uses the latest Jolt repo. It also uses the Idiorm and Paris libraries, and includes Pusher and Simperium.  

#### INSTALL COMPOSER

If you have not installed Composer, do that now. I prefer to install Composer globally in /usr/local/bin, but you may also install Composer locally in your current working directory. For this tutorial, I assume you have installed Composer locally.

[http://getcomposer.org/doc/00-intro.md#installation](http://getcomposer.org/doc/00-intro.md#installation)  

#### CREATE A JOLT FRAMEWORK APPLICATION

After you install Composer, run this command from the directory in which you want to install your new Jolt Framework application.

    php composer.phar create-project freekrai/jolt-skeleton [my-app-name]

Replace [my-app-name] with the desired directory name for your new application. You’ll want to point your virtual host document root to your new application’s directory.  

#### Built-in server

With PHP 5.4 and up, we have a built-in web server, this is handy for local development.

You can run your new app locally using the following command in the terminal:

    php -S localhost:8888 server.php

This will route all processes through the server.php file, which whill then treat this the same as if it was on a web server. This lets you handle local development nicely.  

#### Structure

The Jolt Skeleton Application comes complete with a few pieces already in place.

1.  SQLite database located in content/data/data.sqlite, this database holds user information, it also has a post table for doing whatever else you may want it to do.

2.  Views, all output is handled by the views folder located in content/views/ the filenames correspond to actions used by the system.

3.  User system, you can quickly set up a user system with the /signup, /login and /dashboard actions that are already set up. Once logged in, you will also see a user dashboard and the ability to manage other users.

You can keep these, or remove them at your leisure, I just fiind it easier to get going when you already have something to work with.

Enjoy :)

---

## Changes In The Wind

#### Released at **February 21,2014**

Jolt has been growing steadily and after talking with several people in the community, the decision has been made to make Jolt PSR-0 compliant and add it as a Composer package.

This will lead to some changes in how you include Jolt, and in how you make calls to Jolt, but won't change too much, and will help make it easier for everyone to use and maintain.

You can view the install page to see how to [install Jolt](https://github.com/freekrai/jolt/wiki/install) now

---

## Controller Class Support

#### Released at **October 25,2013**

We've just added Controller Class support to Jolt's routing system.

This helps us make our apps a little bit cleaner, as we can seperate the routes from the actual code on longer functions:

    <?php
    $app->route('/greet(/:name)', array("controller"=>'Greetings',"action"=>'my_name') );

    class Greetings extends Jolt_Controller{
        public function my_name($name = 'default'){
            $this->app->render( 'page', array(
                "pageTitle"=>"Greetings ".$this->sanitize($name)."!",
                'title'=>'123',
                "body"=>"Greetings ".$this->sanitize($name)."!"
            ));

        }
    }
    ?>

You can also define the route this way:

    <?php
    $app->route('/greet(/:name)', 'Greetings#my_name' );

    class Greetings extends Jolt_Controller{
        public function my_name($name = 'default'){
            $this->app->render( 'page', array(
                "pageTitle"=>"Greetings ".$this->sanitize($name)."!",
                'title'=>'123',
                "body"=>"Greetings ".$this->sanitize($name)."!"
            ));

        }
    }
    ?>

The classes extend our abstract Jolt_Controller class and already grab the $app variable as a class member, you can then store your code in controller classes seperately from the main index.php file, this can help make larger applications cleaner and neater.

Using a controller class, the function that gets called would still contain the variables that you pass, so in the above example, we passed $name as a variable, and the my_name function inside the Greetings class received it.

This works with well alongside our regular routing and just helps make Jolt even more flexible and powerful.

---
