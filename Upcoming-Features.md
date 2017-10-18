* Website for Diamond
* Documentation for Diamond (Planned along with the website)
* Better error messages (Currently this is really hard/not possible with how mixins work in D.)
* Over-all webserver (See the Cryztal repository.)
* Tutorials
* Tons of example projects
* @HttpAuthentication
  * Attribute for a controller to handle authentication.
  * The attribute will be specified with a class that must implement the IControllerAuth interface.
* @HttpDisableAuth
  * Attribute to disable authentication for a specific controller action.
  * This is necessary, because @HttpAuthentication will trigger authentication for all actions within the controller.