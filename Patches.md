Patches are designed to separate logic between accepting the request and generating the response. The pattern we
recommend is that your `entry` function is in charge of parsing URL parameters and query strings, setting defaults,
etc. and putting all necessary data in one place for your `exit` function to use, so that the `exit` function is
guaranteed to succeed.

In fact, we've included an easy way to guarantee data safety for `exit`. `entry` returns
a generic type, though you may not initially realize it because it defaults to `void`.

//TODO: make examples here

Essentially: abstract your failure points into one function, and do your business logic in another.

## intercept(PBRequest): void