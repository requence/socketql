# @requence/socketql

## 1.14.0

### Minor Changes

- 12ecad8: Added support for `graphql` 17 and `ioredis` 6. The peer dependency ranges are now `^16.11.0 || ^17.0.0` for `graphql` and `^5.9.3 || ^6.0.0` for `ioredis`, so existing setups keep working. The `@n1ru4l/*` live query packages were updated to their latest releases, which is required for live queries on root fields without arguments to be invalidated correctly under `graphql` 17.

## 1.13.0

### Minor Changes

- 7608c72: Fixed a bug where `SocketQLProvider` would call `client.connect()` again whenever `onConnect` or `onConnectError` prop references changed, causing a race condition that broke WebSocket auto-reconnect. The `client.connect()` call is now in its own `[client]`-only effect. Callbacks are wrapped with `useEffectEvent` internally so callers never need to worry about referential stability. React peer dependency updated to `^19.2.0` where `useEffectEvent` became stable.

## 1.12.0

### Minor Changes

- 0784258: The `waitOn` option on `useMutation` now accepts a predicate function with the signature `(mutationResult, result, operationName) => boolean`. The mutation result is passed as the first argument, making it straightforward to match incoming subscription events against data returned by the mutation (e.g. waiting for an `ItemCreated` event whose `id` matches the newly created entity). The listener is registered before the mutation fires and buffers results in-flight, so no events are missed even when the server broadcasts before the HTTP response returns.

## 1.11.0

### Minor Changes

- f9d3d8d: Extend `waitOn` in `useMutation` to accept a predicate function `(result: OperationResult, operationName: string | undefined) => boolean` in addition to the existing `string | DocumentNode | Array` forms. Subscription results already flow through `emitExchange`, so the predicate works equally for queries and subscriptions. This enables mutations to wait for a specific subscription event (e.g. matching a returned entity ID) rather than a named live query re-emission.

## 1.10.0

### Minor Changes

- 751084a: Wrap subscription async iteration in wrapExecute so that nested field
  resolvers run within the execution context (e.g. AsyncLocalStorage).
  Previously only the initial subscribe call was wrapped, causing resolvers
  for subscription result types to lose context like socket or branch state.

## 1.9.0

### Minor Changes

- [`fa462df`](https://github.com/requence/socketql/commit/fa462df4150e02f684fdf4aa79aefcd0d849b80c) Thanks [@Torsten85](https://github.com/Torsten85)! - Add React-aware `createClient` that wraps live query push updates in `startTransition`. This prevents live query pushes from triggering Suspense fallbacks while a `useTransition` is pending. The base `createClient` gains a `wrapLiveQueryUpdate` option for custom wrapping.

### Patch Changes

- [`ee4df1e`](https://github.com/requence/socketql/commit/ee4df1e0b1d7d479e8ec9a299b1bb9f87d6735f4) Thanks [@Torsten85](https://github.com/Torsten85)! - Retry live query subscription on revision mismatch instead of throwing.

## 1.8.4

### Patch Changes

- [`268a72d`](https://github.com/requence/socketql/commit/268a72dca67194460b7e79bab7805fb4f6038f47) Thanks [@Torsten85](https://github.com/Torsten85)! - Resolve fragment spreads in queriedFields so that fields from named fragments are included in the field list.

## 1.8.3

### Patch Changes

- [`ac61d80`](https://github.com/requence/socketql/commit/ac61d80420538ef07025401c2cb8d15e1bfc1c52) Thanks [@Torsten85](https://github.com/Torsten85)! - correctly export OperationError as a type

## 1.8.2

### Patch Changes

- [`eb12e0d`](https://github.com/requence/socketql/commit/eb12e0de3d76bba43b0d1f701abc9efbcdc26d9a) Thanks [@Torsten85](https://github.com/Torsten85)! - workaround for bun bundler bug

## 1.8.1

### Patch Changes

- [`c4511f4`](https://github.com/requence/socketql/commit/c4511f44751e461fdde8b89ecd23b667098c9e50) Thanks [@Torsten85](https://github.com/Torsten85)! - reexport urql types, updated depedendencies

## 1.8.0

### Minor Changes

- [`d55df92`](https://github.com/requence/socketql/commit/d55df926c087ab4911ad3545187137000887ffd5) Thanks [@Torsten85](https://github.com/Torsten85)! - Change useQuery hook to return a [data, reexecute] tuple and update the React hooks documentation.

## 1.7.2

### Patch Changes

- [`0a92d2f`](https://github.com/requence/socketql/commit/0a92d2f46935d5f05f93bdfc4b702426e0112776) Thanks [@Torsten85](https://github.com/Torsten85)! - Export the socket.io-client `Socket` type from the client module.

## 1.7.1

### Patch Changes

- [`788ce20`](https://github.com/requence/socketql/commit/788ce20e86ad62f61cc4c94953f0c3cd85b06232) Thanks [@Torsten85](https://github.com/Torsten85)! - fix errors thrown during live query streaming being serialized as `{}` over Socket.IO (causing `[GraphQL] [object Object]` on the client). Errors are now wrapped in proper `GraphQLError` instances with string messages and routed through `formatError`.

## 1.7.0

### Minor Changes

- [`930c224`](https://github.com/requence/socketql/commit/930c224c1b3afa1f066ee58c79af622a457241dd) Thanks [@Torsten85](https://github.com/Torsten85)! - Expose Socket.IO manager's `socket()` method and reconnect events (`onReconnect`, `onReconnectAttempt`, `onReconnectError`, `onReconnectFailed`) on the client.

## 1.6.4

### Patch Changes

- [`adaf649`](https://github.com/requence/socketql/commit/adaf649fa692b0c118546efa9c97c57070c054b5) Thanks [@Torsten85](https://github.com/Torsten85)! - Add `waitOnTimeout` option to `useMutation` and `waitForResult` to support resolving pending mutation wait locks early.

## 1.6.3

### Patch Changes

- [`eb69753`](https://github.com/requence/socketql/commit/eb6975385caf8a609753f9688ecda6e5b249b1a4) Thanks [@Torsten85](https://github.com/Torsten85)! - Deep-serialize live query execution results to JSON-safe primitives before generating diff patches. This ensures custom scalars (such as JS `Date` objects) are correctly serialized to strings and can be compared properly by the diffing engine.

## 1.6.2

### Patch Changes

- [`bab3e1d`](https://github.com/requence/socketql/commit/bab3e1d48ba1935d411f088f53676c2a05029621) Thanks [@Torsten85](https://github.com/Torsten85)! - Fix dist being built with the development JSX transform (`jsxDEV` from `react/jsx-dev-runtime`), which broke consumers in both `vite dev` and `vite build`. The build now explicitly uses `jsx: { development: false }` to emit the production transform (`jsx` from `react/jsx-runtime`).

## 1.6.1

### Patch Changes

- [`26b20cc`](https://github.com/requence/socketql/commit/26b20cc6ffc589f086921a4319f9ade6062d961c) Thanks [@Torsten85](https://github.com/Torsten85)! - Fix production build by using the production JSX transform (`react/jsx-runtime`) instead of the development transform (`react/jsx-dev-runtime`)

## 1.6.0

### Minor Changes

- [`407a891`](https://github.com/requence/socketql/commit/407a891871c4afd383e296bceca46a91185ebcd3) Thanks [@Torsten85](https://github.com/Torsten85)! - exported useSubscription hook

## 1.5.0

### Minor Changes

- [`024d60a`](https://github.com/requence/socketql/commit/024d60af625429333f051fac684516744b790451) Thanks [@Torsten85](https://github.com/Torsten85)! - - `ConnectionError` is now a class (enables `instanceof` checks at runtime)
  - Added `disconnect()` and `reconnect()` methods to the client
  - `SocketQLProvider` accepts `onConnect` and `onConnectError` callback props. When `onConnectError` is set, errors are forwarded to the callback instead of being thrown to the error boundary.

## 1.4.0

### Minor Changes

- [`a8ff751`](https://github.com/requence/socketql/commit/a8ff7511414fe4fb3eb45dcd92df8affd01c4bcf) Thanks [@Torsten85](https://github.com/Torsten85)! - ### Connection lifecycle & error handling
  - **`SocketQLProvider`** — New React provider that wraps URQL's `Provider`, calls `connect()` on mount, and throws connection errors to the nearest error boundary.
  - **`ConnectionRejectedError`** now accepts an optional `data` parameter for structured error context sent to the client.
  - **`ConnectionError`** — New client-side type with `data?: Record<string, any>`, exported from `@requence/socketql/client`.

  ### `createClient` API changes
  - **Returns an extended URQL `Client`** directly instead of `{ client, manager, invalidate }`.
  - **`autoConnect`** now defaults to `false`. Use `SocketQLProvider` or call `client.connect()` manually.
  - **`auth`** option (new) — replaces the previous `onConnect` option for providing auth data.
  - **`onConnect`** option — now a connection success handler (`() => void`), no longer used for auth.
  - **`onConnectError`** option — registers an initial connection error handler.
  - **`client.connect()`** — Initiate the WebSocket connection.
  - **`client.onConnect(cb)`** — Subscribe to successful connections. Returns unsubscribe function.
  - **`client.onConnectError(cb)`** — Subscribe to connection errors. Returns unsubscribe function.
  - **`client.invalidate(target)`** — Unchanged, now a method on the client directly.

  ### Migration

  ```diff
  -const { client, manager, invalidate } = createClient({
  -  onConnect: () => ({ token: getAccessToken() }),
  -})
  +const client = createClient({
  +  auth: () => ({ token: getAccessToken() }),
  +})

  -<Provider value={client}>
  +<SocketQLProvider client={client}>
     <App />
  -</Provider>
  +</SocketQLProvider>

  -invalidate('Users')
  +client.invalidate('Users')
  ```

## 1.3.4

### Patch Changes

- [`f6149d2`](https://github.com/requence/socketql/commit/f6149d27a9392c9eae4a1b91103dddd116f3560e) Thanks [@Torsten85](https://github.com/Torsten85)! - added autoConnect option to client and correctly handle reject connection in onConnect

## 1.3.3

### Patch Changes

- [`02a2e5d`](https://github.com/requence/socketql/commit/02a2e5d6756ae25dfc907c17ed540725ce1c835b) Thanks [@Torsten85](https://github.com/Torsten85)! - allow createClient to be called with no arguments

## 1.3.2

### Patch Changes

- [`7ae6c20`](https://github.com/requence/socketql/commit/7ae6c20a322d221a10ef1004ef1e8fb2abc4b321) Thanks [@Torsten85](https://github.com/Torsten85)! - resolved context typing issue, added "withCredentials" pass through

## 1.3.1

### Patch Changes

- [`c6f5257`](https://github.com/requence/socketql/commit/c6f5257557850fd48e7586cee4d405573a8c877e) Thanks [@Torsten85](https://github.com/Torsten85)! - ensure query results are not mutated

## 1.3.0

### Minor Changes

- [`7b84c4a`](https://github.com/requence/socketql/commit/7b84c4ac913cdc0ea8062f0d3e437217986d8e2a) Thanks [@Torsten85](https://github.com/Torsten85)! - added http endpoint

## 1.2.1

### Patch Changes

- [`704dcc8`](https://github.com/requence/socketql/commit/704dcc852147bc7ac555fb45dac65ef8e68c38f2) Thanks [@Torsten85](https://github.com/Torsten85)! - correctly externalized redis

## 1.2.0

### Minor Changes

- [`23d92c9`](https://github.com/requence/socketql/commit/23d92c91f6ee0159e14fd2d6332147a4784076ad) Thanks [@Torsten85](https://github.com/Torsten85)! - additional way of adding schemas

## 1.1.0

### Minor Changes

- [`342bd59`](https://github.com/requence/socketql/commit/342bd59b523f2e14494605f5207ed61ef0e0e8e1) Thanks [@Torsten85](https://github.com/Torsten85)! - added bun support

## 1.0.0

### Major Changes

- [`a565dc9`](https://github.com/requence/socketql/commit/a565dc93d30c5fa24ee1c8cc4a5456c6b244956a) Thanks [@Torsten85](https://github.com/Torsten85)! - Initial commit
