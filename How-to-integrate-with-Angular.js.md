**THIS PAGE IS WORK-IN-PROGRESS**

![](https://raw.githubusercontent.com/angular/angular.js/master/images/logo/AngularJS.exports/AngularJS-small.png)

[Angular.js](https://angularjs.org/) is a web framework to build single-page applications (SPA). We propose an approach to integrate Linkurious.js into Angular.js by providing a flexible architecture that avoids common pitfalls. We assume a basic understanding of Linkurious.js and you should be familiar with Angular.js.

In this approach a custom Angular.js directive instantiates Linkurious.js, binds events, and handles its lifecycle. As Linkurious.js is responsible for the display and interaction with visualization, a layer of business services on top of it is necessary to provide operations that are specific to your application. A service handles the lifecycle of the business layer for a safe integration into the application.

This approach has been tested with Angular.js v1.3.17 and Linkurious.js v1.0.10.

**The aim is not to provide a ready-to-use directive, as the directive should be crafted to fit the features of your application.**

# Sigma Directive

## Structure

The directive is made of the 4 following files:

* **sigma.module.js** Define the module called *sigma*. It needs to be loaded to get the directive and associated services.
* **sigma.directive.js** Define the directive `sigmaDirective` itself.
* **link.service.js** This service provides the ability to set a function that will be executed during the link phase of the directive instantiation. We use a service so that this function can be set from another service with all the peculiar dependencies that it could need.
* **defaultSigmaConfig.service.js** This service is used to set default arguments for the instantiation of Sigma and its plugins. We use a service so that the configuration can be set at the route resolve time. Directives can only be instantiated synchronously. We need sigma configuration to be retrieved from the server in an async manner. We can do this during the resolve phase of a route transition and set the configuration with the service. It serves as a model for the sigma settings.

## Why a directive?

Linkurious.js is a set of plugins built around an enhanced version of Sigma.js. This library is written in pure Javascript and directly modifies the DOM.

Angular is a framework that handles the complete application lifecycle, page routing, and also modifications to the DOM. It is best practice to alter the DOM on Angular directives only, so we will build a new directive to manage Sigma.js and the desired plugins.

## The idea
- The HTML markup of the directive will contain the DOM element required for Sigma to be instantiated.
- Sigma will be instantiated by the directive during the link phase after the HTML markup of the directive has been inserted in the DOM. The instantiation will be made using the settings provided either with the `defaultSigmaConfig` service or as directive parameters.
- Finally the link function will be executed at the end of all the instantiations. The link function should be used to link the plugins behavior together, set bindings to the DOM events and pass sigma instances to services that may need them.

:warning: This directive handles graph visualization and user interaction. If you need more in depth interaction with the graph such as the addition and removal of nodes and edges, you should write your own business service ([see below](/Linkurious/linkurious.js/wiki/How-to-integrate-with-Angular.js#add-sigma-services)).

## Source code

### 0. Declare the module

This module will contain our directive. Create an Angular.js module called *sigma*, and use a constant to declare the Sigma plugins that need to be instantiated. 

Notice that some plugins do not require to be instantiated because they take benefit of Sigma *monkey patching* system to override existing features. For instance, the plugin [sigma.renderers.linkurious](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.renderers.linkurious) is working just by including its files. Please read the documentation of each plugin.

**Example with the plugin sigma.plugins.locate:**
```js
'use strict';

angular.module('sigma', []).constant('CONFIGURED_PLUGINS', {
    locate: true
  });
```

### 1. Handle default settings

The `DefaultSigmaConfig` service will be responsible for managing the settings that will be used to instantiate Sigma and its plugins.

The objects set with `setSigma` and `setPlugin` will be directly passed to the corresponding constructors of Sigma and of the plugins. Read the Linkurious.js documentation to know which parameters are available. 
:warning: The container of the default render will be set automatically by the directive.

```js
'use strict';

function DefaultSigmaConfigService (CONFIGURED_PLUGINS) {

  var _sigmaConfig = {
    renderer: {}
  };
  var _pluginsConfig = {};

  /**
   * Sets the default configuration for sigma instances throughout the project.
   *
   * @param {Object} sigmaConf - sigma settings
   */
  this.setSigma = function(sigmaConf) {
    _sigmaConfig = sigmaConf;
  };

  /**
   * Sets the default configuration for the specified plugin
   *
   * @throw {Error} Will throw an exception if the specified plugin is not 
   *                handled by this module
   * @param {String} pluginIdentifier - plugin name
   * @param {Object} pluginsConf - configuration
   */
  this.setPlugin = function(pluginIdentifier, pluginsConf) {
    if (CONFIGURED_PLUGINS[pluginIdentifier]) {
      _pluginsConfig[pluginIdentifier] = pluginsConf;
    } else {
     throw Error('Unknown plugin '+ pluginIdentifier);
    }
  };

  /**
   * Gets the default configuration for sigma
   *
   * @returns {Object} - sigma settings
   */
  this.getSigmaConfig = function() {
    return _sigmaConfig;
  };

  /**
   * Gets the default configuration for the specified plugin
   *
   * @throw {Error} Will throw an exception if the specified plugin is not 
   *                handled by this module
   * @param {String} pluginIdentifier - plugin name
   * @returns {Object} - plugin settings
   */
  this.getPluginConfig = function(pluginIdentifier) {
    if (CONFIGURED_PLUGINS[pluginIdentifier]) {
      return _pluginsConfig[pluginIdentifier];
    } else {
      throw Error('Unknown plugin '+ pluginIdentifier);
    }
  };
}

angular
  .module('sigma')
  .service('DefaultSigmaConfig', DefaultSigmaConfigService);
```


### 2. Handle the link function

The SigmaLink service will bind a custom link functions, and manage the options consumed by this function. It is then possible to set link options in an Angular.js route ([see below](/Linkurious/linkurious.js/wiki/How-to-integrate-with-Angular.js#module-route)).

The Link function will be executed right after the Sigma instantiation during the [Link phase](https://code.angularjs.org/1.3.17/docs/guide/compiler) of the directive. In that function you have access to the instance of Sigma and the instances of its plugins. Use it to link the behavior of the plugins together and to bind events in the *run block* of a business module ([see below](/Linkurious/linkurious.js/wiki/How-to-integrate-with-Angular.js#init-sigma-and-bind-events)).

```js
'use strict';

function SigmaLinkService() {

  var self = this;

  self.execute = function() {};
  self.executeOptions = {};

  /**
   * Function to be executed at runtime after sigma has been instantiated. 
   * It allows to set bindings between the different plugin instances
   *
   * @param {Function} link - link function. Is executed with 4 parameters:sigma,
   * sigmaPlugins,the sigma DOM container and some options. The sigma object is 
   * an instance of Sigma. The sigmaPlugins object is an object containing all 
   * the plugins instances that have been initialized with their names as keys.
   * The last argument of the link function will be the executeOption object.
   */
  this.setLink = function(link) {
     self.execute = link;
  };

  /**
   * This method allows to store options reference in the service. This option
   * object will be passed to the link function as last argument.
   *
   * @param {Object} linkOptions - Object passed as last argument of the link
   * function
   */
  this.setLinkOptions = function(linkOptions) {
    self.executeOptions = linkOptions;
  };

  /**
   * Cleans up Link options.
   */
  this.clearLinkOptions = function() {
    self.executeOptions = {}
  };
}

angular
  .module('sigma')
  .service('SigmaLink', SigmaLinkService);
```

### 3. Write the HTML markup

This is the DOM element that will contain the Sigma graph visualization.

```html
<sigma-directive></sigma-directive>
```

The directive takes two *optional* attributes:

* **settings:** Overrides the default Sigma settings provided by the `DefaultSigmaConfig` service.
* **plugins-settings** Overrides the default Sigma plugins settings provided by the `DefaultSigmaConfig` service. If this is used, only the plugins with specified settings will be instantiated. If a plugin doesn't need settings but still needs to be instantiated, set the setting value to `true`.

**Example:**

```html
<sigma-directive
	settings="{key1: value1}"
	plugins-settings="{pluginName1: settings, pluginName2: true}">
</sigma-directive>
```

### 4. Write the directive

**The Sigma directive will create an instance of Sigma**, set the container of the default renderer, eventually **create the instances of the Sigma plugins**, and execute the link function.

Write the Sigma directive according to the features of your application.

**Example of a minimal directive without plugin:**
```js
'use strict';

function sigmaDirective(DefaultSigmaConfig, SigmaLink) {
  return {
    restrict: 'E',
    scope: {
      settings: '=',
      pluginsSettings: '@'
    },
    link: function(scope, element) {

      var sigmaSettings = (scope.settings) ? 
        scope.settings : DefaultSigmaConfig.getSigmaConfig();

      sigmaSettings.renderer.container = element[0];

      var sigmaInstance = new sigma(sigmaSettings);

      // The callback function is where all the bindings and links will happen.
      // The way the plugin should behave depends on the app.
      SigmaLink.execute(
        sigmaInstance, {}, element[0], SigmaLink.executeOptions
      );
    }
  }
}

angular
  .module('sigma')
  .directive('sigmaDirective', sigmaDirective);
```


**Example of a more complete directive:**
```js
'use strict';

function sigmaDirective(DefaultSigmaConfig, SigmaLink) {
  return {
    restrict: 'E',
    scope: {
      settings: '=',
      pluginsSettings: '@'
    },
    link: function(scope, element) {

      var sigmaSettings = (scope.settings) ? 
        scope.settings : DefaultSigmaConfig.getSigmaConfig();

      sigmaSettings.renderer.container = element[0];

      var pluginsSettings = scope.pluginsSettings;
      // Variable declaration for plugins dependencies
      var plugins = {};
      var sigmaInstance = new sigma(sigmaSettings);

      // By default, we enable all plugins provided by the SDK, unless
      // some plugins settings are specified as attributes.
      //
      // If some plugins settings are specified, only the plugins set
      // will be activated with the settings provided
      //
      // if a plugin doesn't require any settings, just set its name to true.
      // ex: pluginSettings.activateState = true
      if(
        (!pluginsSettings || _.keys(pluginsSettings).length == 0) &&
        sigma.plugins
      ) {

        plugins.locate = sigma.plugins.locate(sigmaInstance,
          DefaultSigmaConfig.getPluginConfig('locate'));

      } else {

        if (pluginsSettings.locate) {
          plugins.locate = sigma.plugins.locate(
            sigmaInstance, pluginsSettings.locate
          );
        }
      }

      // The callback function is where all the bindings and links will happen.
      // The way the plugin should behave depends on the app.
      SigmaLink.execute(
        sigmaInstance, plugins, element[0], SigmaLink.executeOptions
      );
    }
  }
}

angular
  .module('sigma')
  .directive('sigmaDirective', sigmaDirective);
```

# Integration

Let's use the directive in the application now. A module called *myVizModule* will contain the graph visualization. This module will also contain various services to access the Sigma API and its plugins to create a business layer.

## Module route

The application has a state **'myviz'**. On entering this state, we set the link options that are needed to initialize the graph visualization (e.g. after retrieving the graph data). On leaving this state, we clean the services of *myVizModule* ([see below](/Linkurious/linkurious.js/wiki/How-to-integrate-with-Angular.js#myvizcleanupservice)).

In this example we use [ui-router](https://github.com/angular-ui/ui-router) instead of the standard router.

**Example of route:**
```js
'use strict';

angular.module('myVizModule')
  .config(function($stateProvider){

    $stateProvider
      .state('myviz', {
        parent: 'app',
        url: '/myviz/:id',
        templateUrl: '/app/components/myviz/myviz.html',
        controller: 'myVizCtrl',
        controllerAs: 'myVizCtrl',
        resolve: {
          init: function($stateParams, Promise, SigmaLink) {
            var graphData; 
            // ... get graph data corresponding to $stateParams
            SigmaLink.setLinkOptions(graphData);
            return Promise.resolve();
          }
        },
        onExit: function (MyVizCleanupService) {
          MyVizCleanupService.clean();
        }
      }
```

## Configure Sigma and its plugins

Configure Sigma and its plugins with the `setSigma` and `setPlugin` methods of the `DefaultSigmaConfig` service. Then write the link function that bind the events of the Sigma instance and its plugins.

**Example:**
```js
angular
  .module('myVizModule', [])
  .run(function(SigmaLink, DefaultSigmaConfig) {

    // Instantiate Sigma:
    DefaultSigmaConfig.setSigma({
      renderer: {
        type: 'canvas'
      },
      settings: {
        defaultEdgeType: 'tapered',
        font: 'robotoregular',
        defaultLabelColor: '#2e2c2d',
        defaultLabelSize: 12,
        labelThreshold: 5,
        defaultEdgeLabelSize: 12,
        edgeLabelThreshold: 7,
        labelHoverShadow: ''
      }
    })

    // Instantiate the locate plugin
    DefaultSigmaConfig.setPlugin('locate', {
      zoomDef: 0.3,
      animation: {
        node: {
          duration: 400
        },
        edge: {
          duration: 400
        },
        center: {
          duration: 300
        }
      }
    });

    // ...

    SigmaLink.setLink(function(sigmaInstance, sigmaPlugins, sigmaDOMElement, options) {
    //Init all the services related to the visualization with the sigma instance.
    SigmaLifeCycleService.init(sigmaInstance, sigmaPlugins);

      // Bind Sigma and plugins events
      sigmaInstance.bind('doubleClickNode', function (event) {
        // do something
      });

      SigmaLink.clearLinkOptions();
    });
  });
```

## Add Sigma services

Sigma services will provide a business layer between the application and the Sigma API and plugins. The goal is to encapsulate Sigma and the plugins completely while exposing only methods that will be used by the application. Write down the business logic here with the graph here.

**Example:**

```js
'use strict';

function SigmaLocateService(){

  var self = this;

  // ----------------------------------------------------------------------
  //                         LifeCycle Management
  // ----------------------------------------------------------------------

  var
    _sigmaInstance,
    _locate;

  /**
   * To be called before ANY method can be called to initialize services.
   * Should be handled by the SigmaLifeCycleService.
   *
   * @param {Object} sigma  - sigma instance.
   * @param {Object} locate - sigma locate plugin instance used in the
   *                          visualization
   */
  self.init = function(sigma, locate){
    _sigmaInstance = sigma;
    _locate = locate;
  };

  /**
   * Should be called by the SigmaLifeCycleService to clear sigma from memory.
   */
  self.destroy = function(){
    _sigmaInstance = null;
    _locate = null;
  };

  // ----------------------------------------------------------------------
  //                              Location API
  // ----------------------------------------------------------------------

  /**
   * Locate the specified nodes and their neighbors.
   *
   * @param {String[]|String} nodes List of node ids or node id
   * @returns {SigmaLocateService} - The current instance.
   */
  self.locateNodes = function(nodes) {
    _locate.nodes(nodes);
    return self;
  };

  /**
   * Center the camera on the specified nodes.
   *
   * @param {String[]|String} edgeIds - Array of edge ids or edge id
   * @returns {SigmaLocateService} - The current instance.
   */
  self.locateEdges = function(edgeIds) {
    _locate.edges(edgeIds);
    return self;
  };

  /**
   * Center the camera on the view.
   *
   * @returns {SigmaLocateService} - The current instance.
   */
  self.locateCenter = function() {
    _locate.center();
    return self;
  };

  /**
   * Zoom in the visualization
   *
   * @returns {SigmaLocateService} - The current instance.
   */
  self.zoomIn = function() {
    sigma.utils.zoomTo(
      _sigmaInstance.camera,
      0,
      0,
      1 / _sigmaInstance.settings('zoomingRatio'),
      { duration: 300 }
    );
    return self;
  };

  /**
   * Zoom out the visualization
   *
   * @returns {SigmaLocateService} - The current instance.
   */
  self.zoomOut = function() {
    sigma.utils.zoomTo(
      _sigmaInstance.camera,
      0,
      0,
      _sigmaInstance.settings('zoomingRatio'),
      { duration: 300 }
    );
    return self;
  };
}

angular
  .module('myVizModule')
  .service('SigmaLocateService', SigmaLocateService);
```


## Manage the lifecycle

In Angular.js, services are instantiated once at application load. Thus, switching between states doesn't clean them up. We need to manage the lifecycle manually.

All Sigma services will be registered in *SigmaLifeCycleService*. This service will initialize all references to Sigma and its plugins across their services and clean everything up on *myVizModule* leave. The cleanup will be called by *MyVizCleanupService* (see below) whereas the initialization will be called from the `sigmaLinks` function.

### MyVizCleanupService

This service is used to clean the instance variables of services on leaving the state **'myviz'**.

All Service in *myVizModule* that have instances variable that need reinitialization on state load should implement a `clean` method, and then register to the cleanup service. The `clean` method will be automatically called on state leave.

**Example:**
```js
'use strict';

function MyVizCleanupService() {

  var self = this,
      _services = [];

  /**
   * Called on all registered services
   */
  self.clean = function() {
    _.forEach(_services, function(service) {
      service.clean();
    })
  };

  /**
   * Adds a service to the clean up routine.
   *
   * @param {Function} service to be cleaned up on leaving.
   */
  self.register = function(service) {
    _services.push(service);
  }
}

angular
  .module('myVizModule')
  .service('MyVizCleanupService', MyVizCleanupService);
```

### SigmaLifeCycleService

This service will handle the lifecycle of Sigma services (i.e. the business layer).

**Example:**
```js
'use strict';

/**
 * Holds the Life Cycle of the Angular services that encapsulate Sigma plugins.
 */
function SigmaLifeCycleService (SigmaLocateService, MyVizCleanupService) {

  var self = this,
      _initialized = false;

  /**
   * Called on the sigma directive and plugin instantiation
   * to pass reference of sigma to the plugins
   *
   * @param sigma
   * @param sigmaPlugins
   */
  self.init = function(sigma, sigmaPlugins) {
    SigmaLocateService.init(sigma, sigmaPlugins.locate);
    _initialized = true;
  };

  /**
   * Called to clean up memory of all variable instances in the sigma services.
   */
  self.clean = function() {
    if (_initialized) {
      SigmaLocateService.destroy();
    }
    _initialized = false;
  };

  MyVizCleanupService.register(self)
}

angular
  .module('myVizModule')
  .service('SigmaLifeCycleService', SigmaLifeCycleService);
```


# Reference

This article is extracted from the internal documentation of Linkurious Enterprise. We strongly advocate that you take a look at these articles on JS and Angular.js best practices.

* [JavaScript Best Practices](http://www.thinkful.com/learn/javascript-best-practices-1/)
* [Angular.Js for Teams](http://toddmotto.com/opinionated-angular-js-styleguide-for-teams/)
* [Scalable folder structure](https://medium.com/opinionated-angularjs/scalable-code-organization-in-angularjs-9f01b594bf06)
* [Top 10 mistakes Angular Js Developper make](https://www.airpair.com/angularjs/posts/top-10-mistakes-angularjs-developers-make)
* [Performance in Angular.js](https://www.airpair.com/angularjs/posts/angularjs-performance-large-applications)
* [Angular 10 000 word guide](https://www.airpair.com/angularjs/posts/angularjs-tutorial)
* [Digging into the controllerAs Synthax](http://toddmotto.com/digging-into-angulars-controller-as-syntax/)
* [Authentication techniques for Angular](https://medium.com/opinionated-angularjs/techniques-for-authentication-in-angularjs-applications-7bbf0346acec)
* [Writing Fast and efficient Js](http://www.smashingmagazine.com/2012/11/05/writing-fast-memory-efficient-javascript/)
* [We have problem with promises](http://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html)
* [Errors in nodeJs](https://www.joyent.com/developers/node/design/errors)

# Performance issues

Never ever `$watch` for changes in `sigmaInstance.graph`. It kill performances because the graph object will be hashed each time the `$digest` cycle is triggered, which may be several times per second. Do not rely on StackOverflow to help you because you will find such [shitty solutions](http://stackoverflow.com/questions/25035027/sigma-js-in-angularjs).

Track memory leaks and watchers using the [angular-performance](https://github.com/Linkurious/angular-performance) Chrome extension.