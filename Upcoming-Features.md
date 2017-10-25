* Website for Diamond
* Documentation for Diamond (Planned along with the website)
* Better error messages (Currently this is really hard/not possible with how mixins work in D.)
* Over-all webserver (See the Cryztal repository.)
* Tutorials
* Tons of example projects

## Planned for v2.3.0
* ACL **(Has been implemented)** -- Available from v2.2.2
  * Should be implemented in a similar manner to authentication, but should have possibility for roles etc.

* Security measures such as secure authentication, CSRF protection etc. **(Has been implemented)** -- Available from v2.2.3

* Support for wildcard routes with @HttpAction **(Has been implemented)** -- Available from v2.2.4
  * Right now it binds up on a specific actions.
  * It should support wildcards like *\** and *{type}*
  * They should optionally be named.
  * Ex. */user/{uint}/groups/{string:groupname}*
    * userid must be of an unsigned 32 bit integer when passed
    * groupname must be of the type string when passed
  * Ex. */books/\**
    * The argument after books can be of any type.
    * This would allow things like */books/bookname* or */books/11234* where 11234 would be the id of the book.
  * Types:
    * {ubyte/ushort/uint/ulong} - Unsigned integers.
    * {byte/short/int/long} - Signed integers.
    * {bool} - A boolean.
    * {string} - A string.
  * <> Can be used in the first entry of the route to use the name of the function as route-action.
    * */<>/{uint}/groups/{string:groupname}*

* @HttpRoutes (Available for Web-apis only) **(Has been implemented)** -- Available from v2.2.5
  * Will set root routes on the controller. This is useful to allow multiple routes accessing the same controller.
  * This is possible with Web-servers already by using same controller for different views, which is why web-apis just need it.

* Allow views to specify if their controller should use the base-view class. Allowing the controller to use multiple views for its actions. **(Has been implemented)** -- Available from v2.2.5

* Move view's layout into a property so it can be changed anywhere at anytime.

* Caching
  * Should be cached per session
  * Caching is enabled at view-level by the metadata which you can specify if caching is enabled and how long its cached.
  * Caching should be stored raw by default (later on mongodb caching should be supported.)
  * Caching also has to be enabled within the web.json file

* Global IP restriction, specified in the web configuration field "globalRestrictedIPs".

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

## Planned for v2.4.0

* @HttpUnitTest
  * Attribute to declare an action as a unittest.

* @HttpUnitTestTrigger
  * Attribute to declare a function as an unittest trigger.
  * Unittest triggeres are used to trigger requests towards unittests.
  * When compiling with version *Diamond_UnitTest* all unittest functions will be automatically invoked by requests.

Example:

```
@HttpUnitTest(HTTPMethod.GET) bool validateData()
{
    auto param0 = view.route.get!int(0);
    auto param1 = view.route.get!string(1);

    return (param0 >= 0 && param0 <= 1000) && (param1 == "message");
}

@HttpUnitTestTrigger UnitTestRequest shouldPass()
{
    auto request = new UnitTestRequest("/tests/validateData");
    request.params = [100, "message"];
    request.expectation = UnitTestExpectation.pass;

    return request;
}

@HttpUnitTestTrigger UnitTestRequest shouldFail()
{
    auto request = new UnitTestRequest("/tests/validateData");
    request.params = [1001, "notMessage"];
    request.expectation = UnitTestExpectation.fail;

    return request;
}
```

* Logging

* Flash messages implemented as an extension to jsapi.
  * Example: *@:flashMessage(name, message, conditions ...);*
    * *@:flashMessage("hello", "Hello World!", FlashCondition.showOnce);* -- will show a message once only.

## Planned for v2.5.0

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

## Planned for v2.6.0

* Localization build-in

* Mongodb caching should be implemented as an extension that can be used for caching rather than the default raw caching.