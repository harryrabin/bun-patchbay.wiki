Patches are designed to separate logic between accepting the request and generating the response. The pattern we
recommend is that your `entry` function is in charge of parsing URL parameters and query strings, setting defaults,
etc. and putting all necessary data in one place for your `exit` function to use, so that the `exit` function is
guaranteed to succeed.

In fact, we've included an easy way to guarantee data safety for `exit`. `entry` returns
a generic type, though you may not initially realize it because it defaults to `void`.

If you wanted to improve the data safety of the UserPage example in the template project, you could refactor it to look
something like this:
```typescript
interface UserPageData {
    username: string;
}

class UserPage extends Patch<UserPageData> {
    entry(req: PBRequest): UserPageData {
        this.parseRouteParams(req);
        this.cookies.init(req);
        console.log("Route parameters: ", this.routeParameters);
        console.log("Query string parameters: ", this.queryStringParameters);
        
        if (this.routeParameters.username === undefined)
            throw new Response("bad request", {status:403});
        
        return  {
            username: this.routeParameters.username
        }
    }

    exit(data: UserPageData): Response {
        return PBUtils.TemplateResponse('user-homepage', {
            user: data.username
        });
    }
}
```

This is a very simplified example – in fact, in this case it wouldn't even be possible for `routeParameters.username`
to be undefined because it's a catchall route parameter – but it shows how you can use this generic type to your advantage
when working with external data.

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