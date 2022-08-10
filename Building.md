PatchBay does not *require* any kind of build phase to run. All environment setup, including TypeScript compilation, is
performed on launch. The included build script is just a convenience script that:

1. Clears out the dist folder
2. Runs webpack for your static assets
3. Runs `bun bun` to bundle your app's dependencies.

We encourage modifying the build script to best suit your project. It won't break anything – we just wanted to include
a sensible default that works for many projects out of the box.

## webpack

As discussed in [cookies](https://github.com/harryrabin/bun-patchbay/wiki/Cookies), the default webpack configuration injects some code
into your static JS to keep cookies working transparently. This is its main purpose, and why we recommend always bundling your assets
with the included webpack config.

It will also copy all files that aren't .js files from `/static` to `/dist` – that way, you'll never have to touch the
`/dist` folder, you just build it and leave it alone. This is obviously not disk-efficient for certain larger projects,
but it keeps things pretty and simple for projects without many static assets where the extra disk space is negligible.

Although we recommend keeping the InjectPlugin config as-is (for obvious reasons), the rest of the config is yours to
do with as you please.

## bun bun

Bun has a built-in dependency bundler for your server-side dependencies that works similarly to webpack, but stores
the bundled JavaScript in an extremely efficient binary file called `node_modules.bun` that it will read from on launch
instead of the`node_modules` directory. This has some obvious speed perks for your app, so we included it in the
default build script.