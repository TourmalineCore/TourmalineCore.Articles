# From six deploys to one: a shared sidebar with Module Federation

If you have several frontend services with the same components (for example, a sidebar), you are either already suffering or about to start soon. Our sufferings began with the sixth service.

Add a new item to the sidebar menu. It seems like a five-minute job. For us, it was like six circles of hell: six pull requests, six reviews, six deploys, and countless CI pipeline runs for a single line in the navigation menu.

We started looking for a solution. We considered several options and chose Module Federation. We wrote a prototype, tried a couple of plugins, found a couple of bugs, fixed them, and integrated it into the codebase of our production services. Since then, the shared UI structure has been maintained and deployed separately from all the services for two years without any problems.

In this article, we will take a retrospective look at two plugins for implementing Module Federation: where they stood two years ago and where they are now, what the Vite configuration looks like for each plugin taking a close look at technical details and limits – some parts may be challenging, but you can find the section you need in the table of contents or go straight to a practical example.

- [How it all started](#how-it-all-started)
- [What are our options for solving this problem?](#what-are-our-options-for-solving-this-problem)
  - [npm package](#npm-package)
  - [Monorepo](#monorepo)
  - [Monolithic frontend](#monolithic-frontend)
  - [Single SPA](#single-spa)
  - [Module Federation](#module-federation)
- [How Module Federation works](#how-module-federation-works)
- [What a URL consists of](#what-a-url-consists-of)
- [Services in the prototype](#services-in-the-prototype)
- [Path-based vs. domain-based architecture](#path-based-vs-domain-based-architecture)
- [Main configuration fields](#main-configuration-fields)
- [Choosing a plugin: why the official one wasn't suitable](#choosing-a-plugin-why-the-official-one-wasnt-suitable)
- [Current state of support](#current-state-of-support)
- [Configuration for @originjs/vite-plugin-federation](#configuration-for-originjsvite-plugin-federation)
- [Configuration for @module-federation/vite](#configuration-for-module-federationvite)
- [Comparing remotes syntax](#comparing-remotes-syntax)
- [Dynamic navigation](#dynamic-navigation)
- [Using the remote in host code](#using-the-remote-in-host-code)
- [Shared dependencies: what's mandatory and what's optional](#shared-dependencies-whats-mandatory-and-whats-optional)
- [Launch order for local development](#launch-order-for-local-development)
- [Final architecture](#final-architecture)
- [Known limitations](#known-limitations)
- [A complete checklist for Module Federation on Vite](#a-complete-checklist-for-module-federation-on-vite)
- [Conclusion](#conclusion)

> All the code from this article is in the [articles-module-federation](https://github.com/TourmalineCore/articles-module-federation) repository. It has three separate prototypes, each with a working Docker Compose setup. Examples of production services: [inner-circle-layout-ui](https://github.com/TourmalineCore/inner-circle-layout-ui) (remote) and [inner-circle-books-ui](https://github.com/TourmalineCore/inner-circle-books-ui) (host).

## How it all started

Let's look at the main character of our article: here it is, the frontend of the Inner Circle service.

<p align="center">
  <img src="images/inner-circle.png" loop=infinite>
</p>

Inner Circle is our open-source product for staff management. From the start, it was built using a modular approach: a customer can deploy the entire system or only the modules they need. For example, they can use only the Library and Time Tracker modules.

Each module is an independent pair of services: a backend and a frontend, with their own repositories and CI/CD pipelines. On the frontend, this is implemented using microfrontends: independent applications united by a shared UI structure (header, footer, sidebar). We call this structure the layout.

<p align="center">
  <img src="images/layout.png" loop=infinite>
</p>

When there were only two or three services, everything relied on copying. Each service had its own copy of the layout.

Two events happening at the same time forced us to rethink the architecture. A seventh service was on the horizon — which meant another copy of the layout component and yet another place to deploy updates. At the same time, we started discussing a move from Webpack to Vite and from React 17 to React 18\. By then, Vite was well established, gave a clear improvement in build speed and developer performance, and dropping support for old browsers finally allowed us to stop maintaining ES5 compatibility. Since we were already overhauling our tech stack, we decided to also address the long-standing pain of the layout duplication.

Let's document our "before" so that we can compare it with the "after" at the end of the article:

The process of rolling out a single change to the layout:

- 6 PRs -> 6 reviews -> 6 deploys for a single line in the navigation menu
- Time from merge to the change being live in all services: hours, sometimes a day
- We had to manually track all 6 deploys and check that all services have the same version of the layout to avoid version drift in production

The state of the architecture:

- 6 copies of the layout in 6 repositories
- Changes in one module do not reach the others automatically, only manually
- The cost of adding the seventh service: one more copy and one more place to roll out updates

## What are our options for solving this problem?

### npm package

The most obvious approach. We move the layout into a separate package, publish it to a registry, and add it as a dependency in all services. But this doesn’t solve the problem: every time the layout changes, we need to publish a new version, then manually update the dependency in each service, rebuild each service and deploy all of them. With six services (and soon seven) and active development of the layout, this turns into constant coordination. This is exactly what we wanted to avoid.

### Monorepo

We considered this too. It would make working with the code easier, reduce the number of PRs and make cross-service changes easier. But for our pipeline, it did not solve the main problem: a change to the shared layout would still require rebuilding and redeploying all services that use it. Our goal was different: we wanted to update the layout independently of the other frontends, without affecting their build and deployment pipelines.

### Monolithic frontend

This was not an option either. From the beginning, the Inner Circle architecture was built around modularity: different parts of the product had to be developed and deployed independently of each other.

### Single SPA

A framework for microfrontends that mounts independent applications on one page. Its distinguishing feature is support for different frameworks on the same page. Since we used React everywhere, framework isolation wasn't necessary, and a full-fledged orchestration layer (Lifecycle API), that would have to be configured for each application, was overkill.

### Module Federation

One service can expose its code via the exposes field, and another can load it at runtime via remotes. There’s no need to rebuild the host applications: once the layout is deployed, all microfrontends pick up the new version the next time the page loads. This is exactly what we needed.

## How Module Federation works

Module Federation (MF) is a mechanism that allows different JavaScript builds to share code at runtime. Each application can be a remote (module provider), a host (consumer), or both.

How it works:

1. During the build process, a "remote" generates a special entry file — by default, remoteEntry.js (though the name can be configured). In our configurations, this file is named `layout.js`, which we will examine later. It defines which modules are exposed and where they can be retrieved from.
2. When the host starts, it dynamically loads this entry file from a specified URL. Once loaded, the required modules can be imported using standard import syntax.
3. Shared dependencies (such as React) can be reused rather than duplicated between the remote and the host. This works as long as the dependency versions match or are compatible under semantic versioning.

An important point: the host does not include the remote’s code in its own bundle at build time. The connection occurs exclusively at runtime. This is exactly why changes to a remote do not require the host to be rebuilt.

This mechanism was introduced in Webpack 5 and has become one of the most common approaches to microfrontends. Vite has no built-in support for it; support is added via plugins. There are two main options:

- [@module-federation/vite](https://www.npmjs.com/package/@module-federation/vite) — the official plugin, maintained by the module-federation organization;
- [@originjs/vite-plugin-federation](https://www.npmjs.com/package/@originjs/vite-plugin-federation) — a popular third-party plugin.

Later in the article, we will compare them from two perspectives: why we chose [@originjs](https://www.npmjs.com/package/@originjs/vite-plugin-federation) two years ago and how both plugins look today. Then, we will examine the full configuration for each.

## What a URL consists of

Throughout the rest of this article, you will encounter the terms *origin*, *hostname*, *port*, and *path* — let’s break them down using a single example.

<p align="center">
  <img src="images/components-of-a-url.png" loop=infinite>
</p>

- The **scheme** (`http`), **hostname** (`localhost`), and **port** (`4000`) together form the **origin**. It is this origin that a browser compares when determining whether a server is "internal" (trusted/same-origin) or "external" (untrusted/cross-origin). Mechanisms like CORS, for instance, are based on this comparison.
- The **path** (`/layout/assets/layout.js`) consists of everything that follows the port and precedes the `?query` and `#fragment` (if present).

When each service is run locally on its own port (`localhost:4000`, `localhost:4001`, `localhost:4002`), they share the same hostname, but their ports — and consequently their origins — differ. In Docker Compose and in a production environment, all services share the same origin (example.com) and are distinguished only by their paths (`/layout`, `/host-a`, `/host-b`).

## Services in the prototype

Throughout the examples, three names recur: layout, host-a, and host-b. These are services from [the repository’s prototypes](https://github.com/TourmalineCore/articles-module-federation): layout is a remote containing a shared UI shell, while host-a and host-b are two independent demo applications that consume it. Each has its own pages (Home and About for host-a; Dashboard and Reports for host-b), but both pull their header and sidebar from the layout.

<p align="center">
  <img src="images/load-the-layout.png" loop=infinite>
</p>

The relationship is one-way: host-a and host-b know about the remote layout through their own configurations, whereas the layout knows nothing about them (except as described in the dynamic navigation section below).

## Path-based vs. domain-based architecture

Before we examine the configurations, it is important to understand the architectural choice that shapes everything else.

There are two approaches to hosting microfrontends:

**Domain-based**: each microfrontend is hosted on its own subdomain (e.g., layout.example.com, books.example.com).

**Path-based**: all microfrontends share the same domain, each assigned to a specific path (e.g., example.com/layout, example.com/books).

In production and within Docker Compose, we use a path-based approach: all services sit behind a single Nginx instance, sharing one origin.

When developing locally without Docker, each service runs on its own port. From the browser's perspective, they are three independent servers — effectively domain-based, despite the shared hostname.

This is why the prototypes have two .env files: .env.domain-based with absolute URLs for local run (for example, `http://localhost:4000/layout/assets/layout.js` in the `@originjs` prototype is a full URL that includes the origin: scheme, host, and port) and .env.path-based with relative paths (`/layout/assets/layout.js`) for Docker and production. The file names follow the architecture approach, not the runtime environment: .env.path-based isn't only for "real" production, the same file also fully handles local startup via Docker Compose, because the services share one domain there too. The contents of the .env files depend on the plugin and will be explained below when we get to the configurations. The architecture choice determines the configuration that follows.

## Main configuration fields

Let's look at the fields in vite.config used in the configuration files below.

**base** is the public base path that Vite prepends to static asset links and paths in the built HTML. With `base: '/layout'`, an import of `/assets/logo.png` resolves to `/layout/assets/logo.png`. This is an Absolute URL pathname (see the [documentation](https://vite.dev/config/shared-options.html#base)) — a path without a scheme or host, meaning it's relative. This is essential in a path-based architecture: a URL with a domain would tie assets to a specific host, and the build would break when changing environments.

**server.port** — the port on which Vite runs the dev server (default: 5173, see the [documentation](https://vite.dev/config/server-options.html#server-port)).

**server.origin** — the address (scheme, host, port) that Vite prepends to asset URLs in dev mode (see the [documentation](https://vite.dev/config/server-options.html#server-origin)). Without it, local development across multiple ports runs into problems: the browser will look for remote service assets on the port of the current tab, not where they are actually served. This is because port and origin are different settings: port is where the dev server listens, and origin is the address Vite inserts into generated asset links. Without origin, these links are relative, and the browser always resolves relative URLs to the address of the currently open page, meaning the host’s port, not the remote’s port.

This field only works in dev mode; it is not used in build (production) mode. Only the `@module-federation/vite` plugin needs it, which in dev mode builds the publicPath of the remote service as `server.origin + base`.

The **name** is the unique name of the application within the MF system. The runtime uses it as a key to register and locate module containers, and Webpack, in the classic var format, also uses it as the name of a global container variable — that's why a hyphen in the name breaks the build. In the ESM modes of both Vite plugins, a hyphen works, but we use underscores everywhere (`host_a`): this single rule keeps compatibility with a Webpack remote and provides a consistent style for the name and the keys in remotes.

**filename** is the name of the entry file that the remote generates during the build. This is the file that the host references in remotes. Note that the final URL for this file varies between plugins. `@module-federation/vite` places it at the root of the build (`/layout/layout.js`), while `@originjs` places it at the assets folder (`/layout/assets/layout.js`).

**exposes** — an object of the form `{ "import_path": "file" }`: modules that the service exposes. A remote service parameter. The entry `'./layout': './src/Layout.tsx'` exposes the component under the path `./layout`, and the host imports it as `layout/layout`. The two parts of this import come from different places: the first (`layout`) is the key under which the host registered remote in its remotes (in our case, it matches the name remote, but it is the key from remotes), the second is the path `./layout` from exposes without the leading `./`. This is clearly illustrated in the example from the section on dynamic navigation: host-a exposes `./nav`, and layout imports it as `host_a/nav` — the first part is from remotes, the second from exposes.

**shared** — dependencies shared between host and remote so they are not loaded twice. Two forms are supported: an array (`['react']`) and an object with additional parameters, such as a singleton. We'll cover shared in more detail, including what should and shouldn’t be shared, in a separate section below.

**build.target** specifies the JavaScript standard that Vite compiles code against: which modern constructs are left as-is, and which are converted to older syntax. For Module Federation on Vite, a key consideration is that the code generated by plugins uses top-level await, so the target must support it. Top-level await was introduced in ES2022 and is supported in Chrome, Edge, Firefox 89+ and Safari 15+ (see the [compatibility table](https://caniuse.com/mdn-javascript_operators_await_top_level)). Two years ago, in Vite 4, the default target ('modules', roughly Chrome 87\) didn't support it, and the build failed with the esbuild error "Top-level await is not available in the configured target environment", and this requirement wasn't immediately obvious from the plugin documentation. In Vite 7, the default was raised to 'baseline-widely-available' (Chrome 107+, see the [documentation](https://v7.vite.dev/config/build-options#build-target)), and in Vite 8, the "baseline" bar was raised even higher — to Chrome 111 / Firefox 114 / Safari 16.4 (as of 01/01/2026, Baseline Widely Available), and everything works out of the box. We still set `target: 'esnext'` explicitly: it's a documented requirement of both plugins, and it protects against accidental target downgrades in the future.

## Choosing a plugin: why the official one wasn't suitable

Two years ago we started with the official `@module-federation/vite` plugin.

<details>
<summary>This is what the layout config looked like shortly before we gave up on it.</summary>

```ts
import { federation } from '@module-federation/vite'
import path from 'path'

export default defineConfig({
  server: {
    origin: `http://localhost:40100`,
    port: 40100,
  },
  base: `/layout`,
  plugins: [
    federation({
      name: `inner_circle_layout_ui`,
      filename: 'remoteEntry.js',
      manifest: true,
      exposes: {
        './layout': path.resolve(__dirname, 'src/App.tsx'),
      },
      shared: {
        react: {
          singleton: true,
          requiredVersion: '^18.2.0',
        },
        'react-dom': {
          singleton: true,
          requiredVersion: '^18.2.0',
        },
      },
    }),
  ],
  build: {
    target: `chrome89`,
    rollupOptions: {
      external: [
        `react`,
        'react-dom',
        `react/jsx-runtime`,
        'virtual:*',
        /^__mf__virtual\//,
      ],
    },
  },
})
```
</details>

Almost every field in this config was added as a workaround. The only exception is `manifest: true`, which we'll cover right away so we don't have to come back to it later.

During the build, it places a JSON description, mf-manifest.json, next to the entry file: what the module exposes, what it requires from other remotes, which shared dependencies are available and at what versions, plus build metadata (see [the full list of fields](https://module-federation.io/guide/advanced/manifest-fields.html)). A manifest isn't needed for loading the remote itself: the entry file is self-contained, containing both the code and all this information.

The manifest has two uses. If you specify it instead of the entry in remotes, preloadRemote becomes available: it preloads remote assets in a targeted way based on the manifest data, rather than waiting for the first request for the module. And it's read by external tools like [Chrome DevTools for MF](https://module-federation.io/guide/debug/chrome-devtool.html). Several features in the extension won’t work without a manifest: dependency graph visualization, singleton/strictVersion checking, and proxying remotes to the local version for debugging without reloading the page.

The manifest is generated by analyzing the build assets, and in large projects this significantly increases build time — the [documentation](https://module-federation.io/configure/manifest.html) explicitly warns about this. It's not enabled in the configs below or in the prototypes: these are minimal configurations intended as a reference to copy, not a full production setup with every option enabled. If you need to preload or debug using Chrome DevTools, `manifest: true` can be added in one line; nothing will break.

Now, the workarounds. `rollupOptions.external` was added because the Docker build failed without it. We set `target: 'chrome89'` because, with the two-year-old version of Vite we were using, the build failed on top-level await when using the default target — a requirement we didn't discover immediately. We used `path.resolve` instead of a simple string because, otherwise the entry file was generated incorrectly. At the same time, we fixed the paths to CSS chunks in production using cssCodeSplit, assetFileNames, and resolve.alias. Additionally, we had to address issues with loading remote assets in a Docker environment, as well as CORS-related problems during local development when using different ports.

Each of these issues was individually solvable, but each new solution created a new problem: the configuration became increasingly layered, masking the symptoms rather than addressing the root cause. It became clear that `@module-federation/vite` in our configuration required significantly more manual adjustments than `@originjs/vite-plugin-federation`, which worked with far less friction.

<details>
<summary>Here is its entire config for the same remote</summary>

```ts
import federation from '@originjs/vite-plugin-federation'

export default defineConfig({
  base: `/layout`,
  plugins: [
    react(),
    federation({
      name: "inner_circle_layout_ui",
      filename: "inner_circle_layout_ui.js",
      exposes: {
        "./layout": "./src/Layout.tsx",
      },
      shared: [
        "react",
        "react-dom",
      ],
    }),
  ],
  build: {
    target: "esnext",
  },
})
```
</details>

`@originjs` has a trade-off worth knowing upfront: it doesn't generate remote entries in dev mode. A remote can't be launched via `vite dev`,  it can only be built (`vite build`) and served via `vite preview` — the [plugin documentation](https://github.com/originjs/vite-plugin-federation#vite-dev-mode) states: "Only the host side supports dev mode." The [plugin's README](https://github.com/originjs/vite-plugin-federation#vite-dev-mode) recommends working around this with `vite build --watch`: the remote builds restart automatically with every code change, while `vite preview`, once running, serves the new build on the next request without needing a restart — all you have to do is refresh the page (this doesn't provide a full hot reload; the tab won't refresh automatically). We've added a script to production-layout to launch it in this mode, and host services, where most development happens, run in normal dev mode with hot reload. If you plan to actively develop the remote itself, `build --watch` eliminates the need for manual rebuild, which would otherwise be a significant inconvenience. `@module-federation/vite` doesn't have this limitation.

So, two years ago we decided to use `@originjs` in production and haven't regretted it: everything has worked fine. But let's take a look at where the plugins stand now.

## Current state of support

`@module-federation/vite` has grown significantly since then: it ships releases several times a month (the current version at the time of writing is 1.23.0, released on September 28, 2026), the documentation has improved substantially, and it has gained features the third-party plugin lacks, including automatic TypeScript type generation for remote modules. We re-tested it for this article, and it worked without the issues we had two years ago. It would be our first choice for new projects.

`@originjs/vite-plugin-federation` is stable and still widely used: at the time of writing (September 2026), it gets roughly 260,000 downloads per week, compared with about 700,000 for the official version. However, the pace of development has slowed significantly: the latest release, 1.4.1, came out in April 2025\. For existing projects already using it, there's no need to switch plugins: it covers basic scenarios well. We would no longer rely on it in new projects.

The [articles-module-federation](https://github.com/TourmalineCore/articles-module-federation) repository contains working prototypes for both plugins, so you can compare them yourself.

## Configuration for @originjs/vite-plugin-federation

<details>
<summary>The remote (layout service from the repository)</summary>

```ts
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'
import federation from '@originjs/vite-plugin-federation'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: Number(env.LAYOUT_PORT),
    },
    base: '/layout',
    plugins: [
      react(),
      federation({
        name: 'layout',
        filename: 'layout.js',
        exposes: {
          './layout': './src/Layout.tsx',
        },
        shared: ['react', 'react-dom'],
      }),
    ],
    build: {
      target: 'esnext',
    },
  }
})
```

</details>

<details>
<summary>The host (host service from the repository)</summary>

```ts
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'
import federation from '@originjs/vite-plugin-federation'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: Number(env.HOST_PORT),
    },
    base: '/host-a',
    plugins: [
      react(),
      federation({
        name: 'host_a',
        remotes: {
          layout: env.LAYOUT_URL,
        },
        shared: ['react', 'react-dom'],
      }),
    ],
    build: {
      target: 'esnext',
    },
  }
})
```

</details>

In `@originjs`, remotes are defined simply as `{ name: url }`. The first option is an absolute URL for local development, the LAYOUT_URL value from .env.domain-based:

```bash
LAYOUT_URL=http://localhost:4000/layout/assets/layout.js
```

The second option uses a relative path for Docker or production, from .env.path-based:

```bash
LAYOUT_URL=/layout/assets/layout.js
```

In the second case, the URL has neither a scheme nor a host, only a path: `/layout/assets/layout.js`. The browser automatically inserts the current page's address. In production and in Docker Compose, the host-a, host-b, and layout are all behind the same Nginx, so the request goes to the same address as the page itself, just at a different path. Nginx sees the `/layout/...` prefix and forwards these requests to the layout container — this rule is defined in nginx-proxy.conf (more on this scheme in the final architecture section below). This ensures that the same built image works in any environment.

> Note the `/assets/` in the path: `@originjs` places the entry file in the build's assets folder, not in the root directory. If you specify `/layout/layout.js`, as with the official plugin, you'll get a 404 when requesting the remote entry.

## Configuration for @module-federation/vite

<details>
<summary>The remote (layout)</summary>

```ts
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'
import { federation } from '@module-federation/vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: Number(env.LAYOUT_PORT),
      origin: env.ORIGIN,
    },
    base: '/layout',
    plugins: [
      react(),
      federation({
        name: 'layout',
        filename: 'layout.js',
        exposes: {
          './layout': './src/Layout.tsx',
        },
        shared: {
          react: { singleton: true },
          'react-dom': { singleton: true },
        },
      }),
    ],
    build: {
      target: 'esnext',
    },
  }
})
```

</details>

<details>
<summary>The host (host-a)</summary>

```ts
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'
import { federation } from '@module-federation/vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: Number(env.HOST_PORT),
      origin: env.ORIGIN,
    },
    base: '/host-a',
    plugins: [
      react(),
      federation({
        name: 'host_a',
        remotes: {
          layout: {
            type: 'module',
            name: 'layout',
            entry: env.LAYOUT_URL,
          },
        },
        shared: {
          react: { singleton: true },
          'react-dom': { singleton: true },
        },
      }),
    ],
    build: {
      target: 'esnext',
    },
  }
})
```

</details>

Here the entry file is located at the root of the build, so the LAYOUT_URL without `/assets/` is `http://localhost:4000/layout/layout.js` locally, and `/layout/layout.js` for Docker/production.

In `@module-federation/vite`, remotes are an object with a type, name, and entry. The type field specifies how the runtime loads the remote. Both 'module' and its synonym 'esm' enable loading via dynamic `import()`. If type is omitted, the plugin defaults to 'var' — a type intended for a classic script that places the remote in a global variable. Vite, on the other hand, builds an entry file in ESM format with import/export inside. This code can't be executed as a regular script, which is why Vite requires `type: 'module'`. Strictly speaking, 'var' is also possible with a Vite remote, but only if the remote additionally generates a classic entry via the [varFilename](https://github.com/module-federation/vite#the-remote-application-configuration) option; for a standard ESM build without it, the only working option is `type: 'module'`.

As for the ORIGIN variable in server.origin, it's only needed in the dev mode, and each application has its own: in .env.domain-based, it's `http://localhost:4000` for the layout, and `http://localhost:4001` and `http://localhost:4002` for the hosts. server.origin isn't used during build, so .env.path-based for this prototype uses a placeholder, `/`. One caveat: in a prototype with dynamic navigation, the same variable is called VITE_ORIGIN, and its value is no longer arbitrary there, as it's also read by the client code. More details in the next section.

## Comparing remotes syntax

```ts
// @originjs/vite-plugin-federation - string
remotes: {
  layout: '/layout/assets/layout.js',
}

// @module-federation/vite - object
remotes: {
  layout: {
    type: 'module',
    name: 'layout',
    entry: '/layout/layout.js',
  },
}
```

`@originjs` has a counterpart to type — the format parameter ('esm' | 'systemjs' | 'var'), but in the short notation `{ name: url }` it is not specified and defaults to 'esm', which suits us.

## Dynamic navigation

Both plugins support bidirectional federation: an application can be both a remote and a host. Simply specify both exposes and remotes in a single config.

In our module-federation-vite prototype, each host exposes its own menu items via MF, and the layout loads them at runtime.

The host exposes its own navigation:

<details>
<summary>vite.config.ts in host-a</summary>

```ts
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    server: {
      port: Number(env.HOST_PORT),
      origin: env.VITE_ORIGIN,
    },
    base: '/host-a',
    plugins: [
      react(),
      federation({
        name: 'host_a',
        remotes: {
          layout: { type: 'module', name: 'layout', entry: env.LAYOUT_URL },
        },
        exposes: {
          './nav': './src/nav.ts',
        },
        filename: 'host-a.js',
        shared: {
          react: { singleton: true },
          'react-dom': { singleton: true },
        },
      }),
    ],
    build: {
      target: 'esnext',
    },
  }
})
```

</details>
<details>
<summary>src/nav.ts</summary>

```ts
export const BASE = `/host-a`
export const origin = import.meta.env.VITE_ORIGIN

export const navItems = [
  { label: `Home`, path: `${BASE}/` },
  { label: `About`, path: `${BASE}/about` },
]
```

</details>

This is where the VITE_ORIGIN variable appears instead of ORIGIN. Vite only exposes variables with the VITE_ prefix (see the [documentation](https://vite.dev/guide/env-and-mode.html)) to client code, but the nav module needs the origin at runtime: the layout uses it to build absolute links to foreign hosts during local development on different ports. The same variable works with both server.origin and the nav module. Therefore, in .env.path-based, it's not "any" but intentionally empty: links become relative, and the same image works with Nginx in any environment.

> Be careful with the VITE_ prefixed variables, they end up in the client-side code.

layout dynamically loads navigation from all hosts:

<details>
<summary>vite.config.ts in layout</summary>

```ts
federation({
  name: 'layout',
  filename: 'layout.js',
  exposes: { './layout': './src/Layout.tsx' },
  remotes: {
    host_a: { type: 'module', name: 'host_a', entry: env.HOST_A_URL },
    host_b: { type: 'module', name: 'host_b', entry: env.HOST_B_URL },
  },
  shared: {
    react: { singleton: true },
    'react-dom': { singleton: true },
  },
})
```

</details>
<details>
<summary>useHostNav.ts</summary>

```ts
export function useHostNav(): NavItemWithOrigin[] {
  const [navItems, setNavItems] = useState<NavItemWithOrigin[]>([])

  useEffect(() => {
    Promise.allSettled([
      import(`host_a/nav`) as unknown as Promise<NavModule>,
      import(`host_b/nav`) as unknown as Promise<NavModule>,
    ]).then(results => {
      const modules = results
        .filter(
          (result): result is PromiseFulfilledResult<NavModule> =>
            result.status === 'fulfilled'
        )
        .map(result => result.value)

      setNavItems(
        modules.flatMap(module =>
          module.navItems.map(item => ({ ...item, origin: module.origin }))
        )
      )
    })
  }, [])

  return navItems
}
```

</details>

Using Promise.allSettled is no accident here: with Promise.all, a single host failure would prevent the entire navigation from loading at once. With allSettled, only the sidebar items for the unavailable host disappear.

What this approach offers: menu items on an existing host can be changed by editing the host itself; the layout doesn't need to be rebuilt — it will pick up the new nav module on the next page load. Connecting a new host, however, still requires editing the layout: adding it to remotes and useHostNav and redeploying.

You're probably wondering: what's the point of dynamic loading if the layout still needs to know something about the hosts? The difference between the approaches isn't whether the layout knows about the hosts, since it knows the URL in both cases. What matters is who owns the list of menu items. With bidirectional federation, each host decides for itself what to display in the sidebar: adding or renaming a menu item is an edit to the host, while the layout merely aggregates the other host's data. With static navigation, the layout stores the list of sidebar items.

In our production solution (inner-circle-layout-ui), we chose static navigation: there aren't many services, their list changes rarely, and a single source of truth in the layout simplifies maintenance. Which approach to choose depends on who should own the navigation: the host or the layout. We may change our minds soon.

## Using the remote in host code

The same applies to both plugins. The remote module can be imported statically, just like a regular component:

```js
import Layout from 'layout/layout'
import { appRoutes } from './pages/routes'

export default function App() {
  return <Layout routes={appRoutes} />
}
```

If desired, the remote component can be wrapped in lazy():

```js
import { Suspense, lazy } from 'react'
import { appRoutes } from './pages/routes'

const Layout = lazy(() => import('layout/layout'))

export default function App() {
  return (
    <Suspense fallback={<div>Loading layout…</div>}>
      <Layout routes={appRoutes} />
    </Suspense>
  )
}
```

With static import, the app won't render until the remote module is loaded. With lazy(), the host immediately displays the fallback and finishes rendering the layout once it loads.

Note: If the remote never loads, lazy() without an Error Boundary leaves the user with a permanent fallback, so in production, wrap such imports in an Error Boundary with meaningful error handling.

In the originjs and module-federation-vite-static-nav prototypes, hosts use static imports; in the module-federation-vite prototype, the lazy() variant is used. Production hosts import the layout statically.

## Shared dependencies: what's mandatory and what's optional

The same shared configuration must be mirrored in the host service’s config. If `shared: ['react']` is specified in the remote but this field is missing in the host, React will be loaded twice — one copy from each bundle.

**react** — sharing is mandatory. Without it, there will be two independent instances on the page, and hooks will fail with an error like "`Cannot read properties of null (reading 'useMemo')`". React explicitly documents this limitation: for hooks to work, the component and the react-dom that renders it must see the same react module ([Invalid Hook Call, Duplicate React](https://legacy.reactjs.org/warnings/invalid-hook-call-warning.html#duplicate-react)).

**react-dom** — it's paired with React. If it's not shared, the second copy from the remote is just dead weight: the host react-dom still renders the page, but hundreds of kilobytes of extra code stay in the bundle and there may be issues when updating React.

**Libraries that rely on React context** are easy to overlook. The context is tied to the module instance: two copies of the library have two different contexts, and the provider from one copy is invisible to hooks from the other. This is how react-router-dom behaves: BrowserRouter renders the layout, and if the host page calls `<Link>` or `useNavigate()` from its own router instance, it won't find the Router and will fail with an error. The tricky part is that everything appears to work on the host page until the first use of the router.

In our prototypes, only the layout uses the router, so it's not in shared mode: there's only one copy, so there's nothing to conflict with. If the router is needed for host pages, add it to shared in all configs; in the official plugin, set it to `singleton: true`.

**The remaining dependencies** are situational. Generally speaking, it's worth sharing anything that maintains global state or context and should only exist in a single instance. Everything else is safer to leave in each service's bundle, especially if different services pull in different versions of the same library through transitive dependencies.

**As for singleton: true** in `@module-federation/vite`. This option means "exactly one instance of the module must exist in the entire application"; for React, this is exactly what's needed. It's important to understand what happens when versions diverge: the runtime doesn't crash, but prints a warning to the console and loads the higher of the available versions; the side with the lower version receives the warning (see the [shared documentation](https://module-federation.io/configure/shared.html#singleton)). You can't specify a singleton through shared as an array — you need object notation:

```js
shared: {
  react: { singleton: true },
}
```

`@originjs` doesn't have a singleton option. The plugin simply reuses the already downloaded copy if the version passes the requiredVersion check. It's sufficient to have shared as an array, identical in both the host and remote.

## Launch order for local development

When opening the host page, the browser attempts to load the remote entry file. If the remote isn't running at this point, the host page won't work properly. Therefore, the order is important: first the remote, then the host services. With `@originjs`, the remote isn’t launched at all, it is built and served via preview (see the section on choosing a plugin).

The exact failure mode depends on the import method. A static import of a remote component (like Layout in App.tsx of the originjs prototype hosts) blocks the entire module: the first render fails, and the user sees a white screen and an error in the console. The lazy() method without Error Boundary renders the host and stays stuck indefinitely on the "Loading layout..." fallback.

In bidirectional federation (see the section on dynamic navigation), the situation is better: useHostNav calls `import('host_a/nav')` within useEffect, after the first Layout render. If host_a is unavailable at this point, its promise will be rejected, but the React tree has already been rendered: thanks to Promise.allSettled, only the items for this host will be removed from the sidebar, and an error message will appear in the console.

The items don’t reload automatically: nav modules are requested once when the layout is mounted, and when the host is up, its links will only appear on the next page load. In a path-based architecture, this isn't a problem: switching to another service is a regular link with a full page load, so the navigation will update on the first visit. If you need a retry without reloading the page, the official MF has the `@module-federation/retry-plugin`, which automatically retries loading remote modules that failed.

## Final architecture

As you may recall, [@originjs/vite-plugin-federation](https://www.npmjs.com/package/@originjs/vite-plugin-federation) has been in production for two years. Its workflow looks like this:

```mermaid
flowchart LR
    Browser([Browser])

    Browser <-->|"All HTTP requests"| Nginx["nginx<br/>(path routing)"]

    Nginx <-->|"/layout/*"| L["layout-ui<br/>(remote)"]
    Nginx <-->|"/books/*"| B["books-ui<br/>(host)<br/><i>config: remotes: layout</i>"]

```

layout-ui and books-ui never communicate directly. Books-ui knows only the layout address from its config (`remotes: { layout }`), and the browser loads the modules at this address using regular HTTP requests through Nginx.

How it works at runtime:

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant N as nginx
    participant H as books-ui (server)
    participant L as layout-ui (server)

    U->>B: Opens /books
    B->>N: GET /books
    N->>H: Forwards the request
    H->>N: Host app HTML + JS
    N->>B: Response

    Note over B: The host bundle starts.<br/>It declares the "layout" remote.
    B->>N: GET /layout/assets/inner_circle_layout_ui.js
    N->>L: Forwards the request
    L->>N: Remote entry file
    N->>B: Response

    Note over B: The MF runtime requests<br/>the ./layout module.
    B->>N: GET /layout/assets/__federation_expose_Layout-[hash].js and CSS
    N->>L: Forwards the request
    L->>N: Layout JS + CSS
    N->>B: Response

    Note over B: Layout getPageRoutes={...} <br/>renders in the DOM.
    B->>U: Shows the /books page

```

The layout physically exists and is deployed separately, but visually operates as part of the host application.

Moreover:

- All microfrontends can be deployed independently.
- The host doesn't need to be rebuilt when the layout changes.
- Connecting a new service takes a couple of lines in the config and a single import (plus a location in Nginx and, for static navigation, a menu item in the layout).
- CORS is not a concern.
- The solution has been running reliably for two years without incidents.

So, here's our "before" and "after":

<table>
    <thead>
        <tr>
            <th></th>
            <th>Before</th>
            <th>After</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td valign="top">Deploying a single change to the layout</td>
            <td valign="top">6 PRs -> 6 reviews -> 6 deploys</td>
            <td valign="top">1 PR -> 1 review -> 1 deploy</td>
        </tr>
        <tr>
            <td valign="top">The change appears in all services</td>
            <td valign="top">within a few hours, sometimes a day</td>
            <td valign="top">on the next page load (unless the browser has cached the layout entry file, see known limitations section below)</td>
        </tr>
        <tr>
            <td valign="top">Rebuilding host services when the layout changes</td>
            <td valign="top">all 6 are rebuilt and deployed</td>
            <td valign="top">not needed: host services don't know about the layout details</td>
        </tr>
        <tr>
            <td valign="top">Drift monitoring in production</td>
            <td valign="top">manually verifying that all 6 deploys are successful and the versions match</td>
            <td valign="top">nothing to monitor: there's only one layout version</td>
        </tr>
        <tr>
            <td valign="top">Layout copies</td>
            <td valign="top">6 copies in 6 repositories</td>
            <td valign="top">one, in its own repository, deployed independently</td>
        </tr>
        <tr>
            <td valign="top">Connecting a new service</td>
            <td valign="top">another copy and another place to push updates to</td>
            <td valign="top">without a new copy: a couple of lines in the config and an import</td>
        </tr>
    </tbody>
</table>

## Known limitations

The solution works reliably, but there are two points to keep in mind.

**Remote entry caching**. The entry file has a stable name without a hash: without explicit caching headers, the browser may cache it heuristically and show an older version for a while after deployment (see [MDN on HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching#heuristic_caching)). Solution: serve the entry file with no-cache, and hashed chunks with immutable and a long max-age; you just need to make sure the header actually applies to the right location in Nginx.

**Fonts**. The layout includes its own fonts, but if the host service uses a different font and doesn't explicitly load the layout font, the layout will inherit the host service's font. You can fix this by including the required font in the host, or, potentially, by exposing styles from the layout as a separate module. We haven't implemented the latter option yet.

## A complete checklist for Module Federation on Vite

### Configuration

- build.target supports top-level await: esnext or targets no lower than Chrome/Edge/Firefox 89, Safari 15\. The default is already suitable for Vite 7; on older versions without an explicit target, the build will fail.
- base — an absolute path without a host (`/layout`), not a full URL
- For `@module-federation/vite`: `type: 'module'` in remotes, server.origin for dev mode
- For `@originjs`: entry file URL contains `/assets/`; the official plugin has the file in the build root
- For `@originjs`, given that remote doesn't work in dev mode: first build + preview, then hosts (or `vite build --watch` + preview for automatic rebuilding)

### Shared

- The necessary shared dependencies are defined on both sides: only dependencies declared in both host and remote are shared.
- React is always shared (for `@module-federation/vite`, with `singleton: true`).
- react-dom is usually shared with React — otherwise, you get hundreds of extra kilobytes in the bundle and risks when upgrading the React version, but this isn't mandatory.
- Anything that holds context or global state (router, state manager, theme) is shared if it crosses the host-remote boundary.
- Shared dependency versions are compatible between services; MF warnings in the console are not ignored.

## Conclusion

We went from six layout copies and six deployments per changed line to one repository and one deployment. Module Federation turned out to be exactly the tool that solved our problem: host services don't need to be rebuilt when the shared layout changes, and the new layout version reaches users on the next page load.

**The main lessons we learned:**

- The choice of plugin isn't a hard-and-fast rule. Two years ago, the official plugin didn't work out for us, so we switched to `@originjs`. Today, `@module-federation/vite` is mature and actively developing, and we would start with it for new projects.
- Architectural decisions (path-based vs. domain-based, static vs. dynamic navigation) are more important than configuration details: they determine who owns the data and what needs to be redeployed when changes occur.

Don't be afraid of Module Federation and its configuration: it may seem very complicated and painful, but in practice you’ll only run into a few pitfalls. In this article, we've tried to describe and explain everything you might encounter, based on our experience. We hope the checklist and all the information above will help you achieve a convenient configuration for your services.

If you have several services with a common UI framework and are still copying it manually, give it a try. The [repository](https://github.com/TourmalineCore/articles-module-federation) contains three ready-made prototypes with Docker Compose; you can deploy them locally in a few minutes and try out both plugins. Share your questions and your own pitfalls in the comments.

**Useful links**

**Example repositories**

- [articles-module-federation](https://github.com/TourmalineCore/articles-module-federation) — three prototypes from the article
- [inner-circle-layout-ui](https://github.com/TourmalineCore/inner-circle-layout-ui) — production remote (layout)
- [inner-circle-books-ui](https://github.com/TourmalineCore/inner-circle-books-ui) — production host

**Plugins**

- [Module Federation official website](https://module-federation.io/)
- [@module-federation/vite](https://www.npmjs.com/package/@module-federation/vite)
- [@originjs/vite-plugin-federation](https://www.npmjs.com/package/@originjs/vite-plugin-federation)

**Documentation**

- Vite: [server.origin](https://vite.dev/config/server-options.html#server-origin), [base](https://vite.dev/config/shared-options.html#base), [build.target](https://vite.dev/config/build-options.html#build-target), [environment variables, and the VITE\_ prefix](https://vite.dev/guide/env-and-mode.html)
- Module Federation: [shared](https://module-federation.io/configure/shared.html), [retry-plugin](https://module-federation.io/plugin/plugins/retry-plugin.html)
- React: [Invalid Hook Call and React duplicates](https://legacy.reactjs.org/warnings/invalid-hook-call-warning.html#duplicate-react), [lazy() and loading error handling](https://react.dev/reference/react/lazy)
- Browser compatibility: [top-level await](https://caniuse.com/mdn-javascript_operators_await_top_level)
- MDN: [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)

Article author: Anastasia Saraeva

Editing: Maria Yadryshnikova
