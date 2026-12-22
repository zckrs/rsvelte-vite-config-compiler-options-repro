# rsvelte: `compilerOptions` in `vite.config.ts` are not read

Reproduction for [baseballyama/rsvelte#5592](https://github.com/baseballyama/rsvelte/issues/5592).

SvelteKit 3 takes the Svelte options from the `sveltekit(...)` plugin in `vite.config.*` and refuses a `svelte.config.js`. `rsvelte typecheck` and `rsvelte lint` read `compilerOptions` from `svelte.config.*` only, so they report an `await` in markup although the project turns on `experimental.async`. svelte-check reports nothing on the same project.

```sh
npm install
npm run typecheck               # rsvelte 0.9.0
npm run typecheck:svelte-check  # svelte-check 4.8.2
npm run lint                    # rsvelte 0.9.0, with svelte/valid-compile on
```

`npm run typecheck` prints:

```
src/routes/+page.svelte(1,5): error experimental_async: Cannot use `await` in deriveds and template expressions, or at the top level of a component, unless the `experimental.async` compiler option is `true`
```

`npm run lint` reports the same error, as `svelte(valid-compile)`.

`npm run typecheck:svelte-check` finds no error. svelte-check does read `vite.config.ts`: set `async: false` there and it reports `experimental_async` too. svelte-check 4.7.8 gives the same two results.

- [`vite.config.ts`](vite.config.ts): turns on `experimental.async`.
- [`src/routes/+page.svelte`](src/routes/+page.svelte): the component rsvelte reports.
