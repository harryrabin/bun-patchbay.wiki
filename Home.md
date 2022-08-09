Welcome to the PatchBay wiki!

In-depth documentation will be provided here until I get a proper docs site up and running.

# Getting Started

**I recommend reading this whole section before reading the in-depth docs.**

There are four major concepts you'll need to know to begin:

1. `PBRequest` is a class that wraps a native fetch `Request` and adds in some utilities for PatchBay's internal use.
   You can access the wrapped `Request` with the `.raw()` instance method.

2. `Patch` is an abstract class that you will extend to build your logical components.

3. `Router` is an abstract class that is essentially a "folder" of `Patchable`s. You will likely not be extending it,
   but rather using the provided utility classes that extend it.

4. `Patchable` is an interface defining any route that can be put into a router. A `Patchable` just stores its own
   route and a single function that takes a `PBRequest` and returns a `Response`. `Patch` and `Router` both implement
   `Patchable`... meaning Routers can have recursive Routers inside them (and they commonly will). You probably won't
   be using this interface to build your own components, but you can totally prove me wrong on that!

The starting point for your app is the bay.ts file. This module has a default export which we'll call
the *main bay*. In a new project, your main bay looks like this:

```typescript
export default {
    baseURL: "http://localhost:3000",
    port: 3000,
    patches: [
        new StaticAssetRouter("/", "./dist"),
    ]
}
```

Let's break that down! First we've got the `baseURL` property, a string which lets the main router know where it
lives. This is exposed globally as `PB_baseURL`.

Next we have the `port` property, a number which tells Bun what port
to serve on, exposed globally as `PB_port`.

Then, things get interesting with `patches`. This is an array of any objects implementing `Patchable`, which the main
router will use to route top-level requests. Our only patchable in there right now is a `StaticAssetRouter`, a utility
class that serves the assets inside a given directory (in this case `"./dist"`). Notice how we construct a new
`StaticAssetRouter` anonymously, and it just lives in the array. This is how nearly all patchable components will be
created. The first parameter we pass to the `StaticAssetRouter` constructor is its route, `"/"`. This means 

The `launch.ts` file is the entrypoint for a PatchBay app. Its only required functionality is to instantiate the `PBApp`
and tell it to start serving. That's all it needs to do, and out of the box that's all it *will* do. We've kept it
simple on purpose, so you have an easy and clean place to do things like declare a global database instance, set
options for the Bun server, and so on.