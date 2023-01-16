# More info about packages and more:

## What does it mean???:

### src: 
Is short for source.

### "Native ESM":
Stands for "Native ECMAScript Modules." ECMAScript is the official name of the JavaScript programming language. In JavaScript, modules are a way to organize code and share it across different files and programs. They allow developers to export certain functionality from one file and import it into another file.

Before the introduction of the native ESM, developers had to use different tools, such as webpack and Rollup, to bundle their JavaScript in a way that could run in the browser. However, with the introduction of native ESM, the browser now has the ability to handle modules natively, which means that developers can use the standard import and export statements to share their code, without the need for additional tools.

In other words, native ESM is a new way of handling modules in JavaScript, which allows developers to write and organize their code in a modular fashion, and enables the browser to load and run the modules directly, without the need for additional tools.

### Hot Module Replacement (HMR):
Is a feature that allows developers to update parts of a JavaScript application without having to reload the entire page. This means that when a developer makes changes to a module, the updated code is automatically injected into the application without losing the current state of the page. This improves the development experience by providing faster feedback and reducing the amount of time spent on manual reloading. It's a powerful feature that allows developers to update their application's code on the fly, without having to refresh the browser or stop the development server.

## Packages:
### ViteJS:
Vite is a new tool for frontend developers that makes it faster to develop and update JavaScript projects. With Vite, the dev server starts up faster and updates to files are done quickly without rebuilding the whole project. 

Before ES modules were available in browsers, developers had to use tools like webpack, Rollup, and Parcel to bundle their JavaScript in a way that could run in the browser. However, as the amount of JavaScript increases, these tools can take a long time to spin up a dev server, and even with Hot Module Replacement (HMR), file edits can take a couple of seconds to be reflected in the browser.

Vite uses new advancements in the ecosystem such as the availability of native ES modules in the browser and the rise of JavaScript tools written in compile-to-native languages. It improves dev server start time by pre-bundling dependencies using ESbuild, which is written in Go and is 10-100x faster than JavaScript-based bundlers. Vite also serves source code over native ESM, which allows the browser to take over part of the job of a bundler.

When editing a file in Vite, HMR is performed over native ESM. This means that Vite only needs to invalidate the chain between the revised module and its closest HMR boundary, making HMR updates consistently fast regardless of the size of the application. Vite also leverages HTTP headers to speed up full-page reloads.