# Repository instructions

## Version updates

Whenever a change is made to the application, update the application version before finishing the change. Use the next patch version by default unless the change clearly requires a minor or major release.

Keep every version reference in sync:
- `src/version.js` (`APP_VERSION`, without the leading `v`)
- `package.json` and `package-lock.json`
- `README.md` (displayed as `vX.Y.Z`)
- `sw.js` cache name (`taskly-vX.Y.Z`)

Check for any additional references to the previous version and update them too. Keep the version consistency test passing.
