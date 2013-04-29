This document explains the way we want to structure all our client-side Javascript on our web apps. Starting with the way we structure the code, the files & folders, and how to make use of it on Html.

# Asp.net MVC Applications

## Folder Structure

All the client-side JavaScript code in our web apps will live in ```$WebProjectRoot/Scripts``` folder. This excludes other locations like:

- .js files in other folders
- script tags in Html
- C# (Javascript in string literals [make him sad](http://2.bp.blogspot.com/-etZVQkKTxp0/UEZZqlerHkI/AAAAAAAABMY/4UEUtOWi_Vk/s1600/sad.jpg))

Inside thie Scripts folder we have:

```
Scripts/
    lib/ # external libraries
    modules/ # app js modules
    behaviors/ # app js "Behavior" modules (more on these later)
    widgets/ # app js "Widget" modules (more on these later)
    views/ # app js "View Bootstrap" modules (more on these later)
    main.js # require.js main config file
```

Inside the modules folder we use subfolders to build a hierarchy. Each .js file contains (continue from here...)

### Modules

### Classes

## Using Modules on Mvc views

### Widgets

### Behaviors

### View Bootstraps
(Review this name: bootstrap, wireup, register, starter, etc.)

## Bundling

### Declaring

### Generating

### Troubleshooting

# Angular Single-Page Applications

## Folder Structure

The client-side JavaScript code in our web apps will live in ```$WebProjectRoot/Scripts``` folder. This excludes other locations like:

- .js files in other folders
- script tags in Html

Inside thie Scripts folder we have:

```
Partials/ # angular partials or HTML templates
Scripts/
    lib/ # external libraries
    lib/components # bower dependencies (if apply)
    controllers/ # angular controllers
    directives/ # angular directives
    filters/ # angular filters
    services/ # angular services
    app.js # defines the angular application module
    main.js # require.js main config file
    routes.js # angular routes
```

### Recommended Setup [by Angular Documentation](http://docs.angularjs.org/guide/module)
> While the example above is simple, it will not scale to large applications. Instead we recommend that you break your application to multiple modules like this:

> * A service module, for service declaration
> * A directive module, for directive declaration
> * A filter module, for filter declaration
> * And an application level module which depends on the above modules, and which has initialization code.

> The reason for this breakup is that in your tests, it is often necessary to ignore the initialization code, which tends to be difficult to test. By putting it into a separate module it can be easily ignored in tests. The tests can also be more focused by only loading the modules that are relevant to tests.
> The above is only a suggestion, so feel free to tailor it to your needs.