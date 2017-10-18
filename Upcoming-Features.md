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

Example:

```
class AdminAuth : IControllerAuth
{
    bool isAuthenticated(HTTPServerRequest request)
    {
        // TODO: validate whether the request has been authenticated or not ...
        return true;
    }
}

...

@HttpAuthentication(AdminAuth) final class AdminController : Controller!AdminController
{
   ...
}
```

* @HttpDisableAuth
  * Attribute to disable authentication for a specific controller action.
  * This is necessary, because @HttpAuthentication will trigger authentication for all actions within the controller.

Example:

```
@HttpDisableAuth @HttpDefault Status admin()
{
    return Status.success;
}
```

* Compile-time hacking
  * The ability to interact with the Diamond template engine during compile-time, so you can do things like introducing custom grammar etc.
  * This should also be able to parse parts into custom pieces of code etc.

Example:

```
class DiamondHacker : IDiamondCompileTimeInteraction
{
    Grammar[] addGrammar()
    {
        ...
    }

    string parsePart(Part part, out bool parsed)
    {
        ...
    }
}
```

## Planned for v2.2.0

* @HttpVersion
  * Attribute to declare a specific action available for a specific version only.
  * Requires to be compiled with version *Diamond_Version*
  * Routes when using version is as following: {route}/{version}/{action}/{params...} instead of {route}/{action}/{params...}

Example:

```
/// Route: {x}/v1/login
@HttpVersion("v1") @HttpAction(HTTPMethod.GET, "login") Status legacyLogin()
{
    ...
}

/// Route: {x}/v2/login
@HttpVersion("v2") @HttpAction(HTTPMethod.GET) Status login()
{
    ...
}
```

* @HttpUnitTest
  * Attribute to declare an action as a unittest.
  * When compiling with version *Diamond_UnitTest* all unittest functions will be automatically invoked by requests.
  * The attribute takes values that can be used to indicate how the request is processed, what data is send etc.

Example:

```
@HttpUnitTest("params 0 int(0,1000); params 1 string(\"message\");") bool validateData()
{
    auto param0 = view.route.get!int(0);
    auto param1 = view.route.get!string(0);

    return (param0 >= 0 && param0 <= 1000) && (param1 == "message");
}
```

* @HttpRestricted
  * Will restrict the action to the specifed addresses in the web configuration field "restrictedIPs"
  * This is useful to make actions available only in specific server environments
  * Note: views will have a "restricted" field in the metadata which takes a boolean value.
    * This field indicates whether the view is only available for the specific addresses.

Example:

```
@HttpRestricted @HttpAction(HTTPMethod.GET) Status admin()
{
    ...
}
```