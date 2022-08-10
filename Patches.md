Patches are designed to separate logic between accepting the request and generating the response. The pattern we
recommend is that your `entry` function is in charge of parsing URL parameters and query strings, setting defaults,
etc. and putting all necessary data in one place for your `exit` function to use, so that the `exit` function is
guaranteed to succeed.

In fact, we've included an easy way to guarantee data safety for `exit`. `entry` returns
a generic type, though you may not initially realize it because it defaults to `void`.

//TODO: make examples here

Essentially: abstract your failure points into one function, and do your business logic in another.

### intercept(PBRequest): boolean (coming in 0.1.4)

This is generally for edge cases, but can be very useful. It's a special function that allows the Patch to return control to the router and fall through before it runs. Think of the name as a question: if you want it to intercept and hand control back to the parent, return `true`; if you want it to continue without intercepting, return `false`.

It is a bad idea to use `this` inside this function, because it is not controlled by the mutex that gives incoming requests exclusive access to `this`.

One use of this function is to have two separate patches for different HTTP methods on identical routes:

```typescript
class GetTweet extends Patch {
    intercept(req: PBRequest): boolean {
        return req.method !== "GET"
    }
    // ...
}

class PostTweet extends Patch {
    intercept(req: PBRequest): boolean {
        return req.method !== "POST"
    }
    // ...
}

class CatchallTweet extends Patch {
    // leave intercept undefined
    // ...
}

// Then the router's patchables should look like:
[
    new GetTweet("/tweet"),
    new PostTweet("/tweet"),
    new CatchallTweet("/tweet")
]
```