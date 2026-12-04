# riot-issue-3078

Minimal reproduction for the hot module reloading bugs that remain in
[riot/riot#3078](https://github.com/riot/riot/issues/3078) after the fix in `riot` 10.1.7
and `@riotjs/hot-reload` 10.0.1.

Uses only published packages: `riot` 10.1.7, `@riotjs/hot-reload` 10.0.1,
`@riotjs/compiler` 10.0.5, `@riotjs/parcel-transformer-riot` 10.0.0 and `parcel` 2.16.

## Steps

```bash
npm install
npm start
```

Open the page Parcel prints (http://localhost:1234 by default), then:

1. Click **increment**. Every component shows `v1 - count: 1`.
2. **A component rendered more than once.** In `child.riot`, change `v1` to `v2` and save.
   Both children show `child v2 - count: 1`. Click **increment**.
   - **Expected:** both show `child v2 - count: 2`
   - **Actual:** the second one shows `child v2 - count: 1`. Only the first instance is
     still connected to its parent, so the others stop receiving props.
3. **A parent that skips an update.** `memo.riot` has a `shouldUpdate` that only re-renders
   when `count` changes. In `memo-child.riot`, change `v1` to `v2` and save. It shows
   `memo-child v2 - count: 2`. Click **increment**.
   - **Expected:** `memo-child v2 - count: 3`
   - **Actual:** `<memo-child>` contains two copies of its template: `memo-child v2 - count: 2`
     and `memo-child v2 - count: 3`. The first copy is an orphaned instance that is never
     unmounted.
4. **A component that has not been rendered yet.** In `late-child.riot`, change `v1` to `v2`
   and save, then click **show late-child**.
   - **Expected:** `late-child v2 - count: 3`
   - **Actual:** `late-child v1 - count: 3`. The version from the initial page load is
     rendered.

No errors are logged to the console at any point, and the page is never reloaded.

## Causes

- **Step 2:** for the first `<child>`, `reload()` in `@riotjs/hot-reload` re-renders the
  parent, which also swaps in the new version of the second `<child>`. When `reload()` reaches
  the second `<child>`, it assumes the swap failed and remounts it by hand, disconnected from
  the parent.
- **Step 3:** `reload()` expects the parent's `update()` to swap the child right away. When
  `shouldUpdate` skips the update, `reload()` mounts its own copy, and the parent's next
  re-render mounts a second one on top.
- **Step 4:** in Riot core, each parent keeps a private list of its child components.
  `reload()` can only update the lists of parents rendering the component at that moment, so
  any other parent keeps the old version.

## Relation to `@riotjs/route`

Children of a `<route>` hit the same bugs. `<router>` delays re-rendering its slot to the next
animation frame, which has the same effect as the `shouldUpdate` in step 3: the child of the
active route is duplicated. The child of a route that is not active is never rendered, as in
step 4, so it stays at its old version.

## Suggested fixes

- **`@riotjs/hot-reload` (steps 2 and 3):** record every instance before re-rendering
  anything, re-render each parent once through its template (bypassing `shouldUpdate`), and
  never mount a copy by hand when the parent already has the new implementation.
- **Riot core (delayed re-renders, such as `<router>`):** when the tag binding swaps in a new
  implementation, pass the old tag's state to the new one, so state survives whenever the
  swap happens.
- **Riot core (step 4):** resolve child components to their latest implementation when they
  are rendered, through a resolver hook that `@riotjs/hot-reload` installs (as proposed in
  the issue), instead of patching each parent's private list of children.
