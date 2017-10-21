# Authentication

Authentication can be done easily in Diamond using attributes in your controllers.

To use authentication you must have a class that implements *IControllerAuth* which can be found in the module *diamond.controllers.authentication* or the *diamond.controllers* package.

The class that implements the interface must be available from the *controllers* package, so make sure you import the module to it from there (Just like you would with controllers normally.)

```

final class TestAuth : IControllerAuth
{
  import vibe.d : HTTPServerRequest;

  public:
  AuthStatus isAuthenticated(HTTPServerRequest request)
  {
      ...
  }

  void authenticationFailed(AuthStatus status)
  {
      ...
  }
}
```

### AuthStatus isAuthenticated(HTTPServerRequest request);

This function is used to validate the authentication of a request.

*AuthStatus* is a class that is used internally to handle the authentication status returned.

It takes the following parameters in its constructor:

```
this(HTTPServerRequest request, bool authenticated, string message = null)
```

If there's no instance of *AuthStatus* returned or if *authenticated* is set to false then *authenticationFailed* will be triggered.

### void authenticationFailed(AuthStatus status);

This function is called when authentication has failed for a request.

Note: The status passed to *authenticationFailed* is the status returned by *isAuthenticated*.

*authenticationFailed* should be used to handle failed authentications.

Example of IControllerAuth implementation:

```
final class TestAuth : IControllerAuth
{
  import vibe.d : HTTPServerRequest;

  public:
  final:
  AuthStatus isAuthenticated(HTTPServerRequest request)
  {
    return new AuthStatus(
        request,
        request.query["username"] == "test" && request.query["password"] == "1234",
        "Invalid username or password."
    );
  }

  void authenticationFailed(AuthStatus status)
  {
    import std.stdio : writefln;

    writefln("Failed auth: %s", status.message);
  }
}
```

To use authentication for a controller ...