The library @nks-hub/rybbit-ts makes it easier to track a website with Rybbit Analytics from TypeScript. It sends no data of its own. It uses Rybbit's script or its official package and adds what is missing when you run them on several websites: a queue, shared event names and a connection to Google Tag Manager.

## What it adds

- Events called before the script loads wait in a queue and are sent in the same order.
- Typed methods cover shops, accounts, forms, search and downloads, with names that match GA4.
- Events already in the dataLayer are taken over, so they need not be defined twice. You choose which ones pass.
- A click on an element with the attribute data-nhr-event is tracked without writing JavaScript.
- The dryRun mode only prints events to the console. This helps in automated tests, whose traffic Rybbit has discarded since version 2.5.

The library writes no cookies and has no runtime dependencies.

## What it needs and how to start

A browser with ES6 and a website registered in Rybbit, on your own server or in the cloud.

```sh
npm install @nks-hub/rybbit-ts
```

Without a build tool it loads as an ordinary script in the page. Events and loading strategies are described in the documentation on [GitHub](https://github.com/nks-hub/rybbit-ts). The licence is MIT. Rybbit itself is developed by another team; this library comes from NKS Hub.
