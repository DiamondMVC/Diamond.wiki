* Website for Diamond
* Documentation for Diamond (Planned along with the website)
* Better error messages (Currently this is really hard/not possible with how mixins work in D.)
* Over-all webserver (See the Cryztal repository.)
* Tutorials
* Tons of example projects

## Planned for v2.1.0

* @HttpAuthentication
  * Attribute for a controller to handle authentication.
  * The attribute will be specified with a class that must implement the IControllerAuth interface.
* @HttpDisableAuth
  * Attribute to disable authentication for a specific controller action.
  * This is necessary, because @HttpAuthentication will trigger authentication for all actions within the controller.
* Compile-time hacking
  * The ability to interact with the Diamond template engine during compile-time, so you can do things like introducing custom grammar etc.
  * This should also be able to parse parts into custom pieces of code etc.
* @HttpVersion
  * Attribute to declare a specific action available for a specific version only.
  * Requires to be compiled with version *Diamond_Version*
  * Routes when using version is as following: {route}/{version}/{action}/{params...} instead of {route}/{action}/{params...}