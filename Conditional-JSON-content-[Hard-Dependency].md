# WARNING: this page is still W.I.P (feature hasn't been released yet)
## Conditional JSON content

Assets or parts thereof can be conditionally included/excluded by adding a `requiresMods` field to the JSON (this includes patches and language files). In this you can specify the following:
- `all`/`allOf` (all are required)
- `any`/`anyOf` (only 1 is required)
- `none`/`noneOf` (none are required)
- `allNotOf` (1 is required to not match, essentially inverted `all`)

*note: If you prefer there is also a [JSON schema](https://github.com/InsanityGod/InsanityLib/blob/master/schemas/requires-mods.schema.json) that describes the fields for a single entry.*

If the `requiresMods` section is not fulfilled the section it is in will be deleted, if this results in an empty file or empty array then the asset itself will be deleted.

Keep in mind that for normal JSON files these conditions are checked after the JSON patches have been applied (`ExecuteOrder` of `0.055`), this way you don't have to worry about "failed because supplied path X is invalid" errors,  while patch files themselves are handled beforehand (`ExecuteOrder` of `0.045`).

### Diagnostics
You can add `"traceRequiresMods": true` beside a rule to enable diagnostics which are logged using `EnumLogType.Notification` (meaning they end up the `main` log).

*note: This meant for debugging, please remember to remove them before you release the mod*

## Examples

```json
{
  "requiresMods": {
    "allOf": [{ "modid": "hunting", "minimumVersion": "1.0.0", "maximumVersionExclusive": "2.0.0" }],
    "noneOf": ["overhaul"]
  },
  "traceRequiresMods": true
}
```