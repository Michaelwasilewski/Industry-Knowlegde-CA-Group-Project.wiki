# More info about packages and more:

## What does it mean???:

src: 
src is short for source.

## Packages:
### ViteJS:
Vite is a new tool for frontend developers that makes it faster to develop and update JavaScript projects. With Vite, the dev server starts up faster and updates to files are done quickly without rebuilding the whole project. 

Before ES modules were available in browsers, developers had to use tools like webpack, Rollup, and Parcel to bundle their JavaScript in a way that could run in the browser. However, as the amount of JavaScript increases, these tools can take a long time to spin up a dev server, and even with Hot Module Replacement (HMR), file edits can take a couple of seconds to be reflected in the browser.

Vite uses new advancements in the ecosystem such as the availability of native ES modules in the browser and the rise of JavaScript tools written in compile-to-native languages. It improves dev server start time by pre-bundling dependencies using ESbuild, which is written in Go and is 10-100x faster than JavaScript-based bundlers. Vite also serves source code over native ESM, which allows the browser to take over part of the job of a bundler.

When editing a file in Vite, HMR is performed over native ESM. This means that Vite only needs to invalidate the chain between the revised module and its closest HMR boundary, making HMR updates consistently fast regardless of the size of the application. Vite also leverages HTTP headers to speed up full-page reloads.