# vue-CRUD

Example app to explore Vue best-practices

## Routing concerns

### Suspense pattern

Although not yet stable, Vue Router supports the suspense pattern, even as an SPA. Suspense handles loading states for us, so by using this feature, our components are greatly simplified.

In fact, we don't even need to store the server data in reactives – we can just use regular constants. When you load inside the component, you initialize state and then update it with the server response. This is unnecessary with Suspense since the server response is already there on first render.

This approach means that we do not store server state at all on the client. This makes the UI easier to reason about.

Note that Next.js can only use Suspense in RSCs. It cannot use it for SPAs. React Router SPA mode uses the loading pattern which also similarly eliminates the need to store loading state in components.

### Key in RouterView

Vue Router generally tries to reuse the same component when transitioning to a route that uses the same one. There are lifecycle methods that you can use to refresh the contents but the important thing is that the developer is responsible for either keeping or destroying previous state.

To reduce complexity, we have chosen to not use this behaviour. Instead we always bust old components and create new ones.

Whenever we want to do a refresh (redirecting to the same URL), we further add a nonce to the URL so ensure that `$route.fullPath` will be changed.

The general thinking here is that, like React Router / Remix, we prefer patterns that are similar to how browsers work. Browsers when used as MPA will always recreate new pages from scratch. No state is carried through from previous pages unless stored in special places like cookies, localStorage, etc. This stateless approach makes UIs easier to reason about.

```
<RouterView :key="$route.fullPath" />
```

## Forms

Considering the advances in native client-side validation, we think that it is unnecessary to sync reactives with form inputs. We just use FormData, validate it using native features, and send it to the server.

This means that we will not store form state in reactives. We will not use `v-model`.

In general, the less state we need for our UIs, the simpler they become.

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```
