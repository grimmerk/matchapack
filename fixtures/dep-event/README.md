# dep-event fixture

The root package defines `predependencies`, `dependencies` and
`postdependencies` scripts. `npm ci` runs them inside reify, after the hidden
lockfile is saved, whenever the tree changed (arborist `reify.js`); each
writes an `ev-<event>.txt` file in the project. The classic engine, removed
before the first release, did not run them (it ran `npm rebuild` and the
seven root events of `ci.js`); this fixture was added when the inject
engine's prototype showed that. The inject engine runs npm's own `npm ci`, so
these scripts run as with plain npm. `scripts/verify-npm.sh` includes this
fixture. Tarballs: see optional-upward's README.
