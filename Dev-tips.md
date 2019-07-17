If you develop a plugin and want to test its integration into your application before publishing it, forget about copying files and use npm or bower link instead.

````bash
cd path/to/linkurious.js
bower link
cd path/to/myapp
bower link linkurious.js
````

The content of the linkurious.js repository will be automatically added as a dependency of your application and synchronized.