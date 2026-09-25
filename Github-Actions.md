## Update translations
Automatically creates a pull request with new translations from crowdin ([using dropbox link as provided by VintageTranslation project](https://github.com/NicIAss/VintageTranslation))

### Setup

New yaml file under ".github/workflows"

```yaml
name: Update translations

on:
  workflow_dispatch:
  schedule:
    - cron: "0 3 * * *"

permissions:
  contents: write
  pull-requests: write

jobs:
  translations:
    uses: InsanityGod/InsanityLib/.github/workflows/update-translations.yml@master
    with:
      MOD_LANG_PATH: "BrainFreeze/assets/brainfreeze/lang"
      TRANSLATION_ZIP: "brainfreeze-theinsanitygod.zip"
```
([example from BrainFreeze](https://github.com/InsanityGod/BrainFreeze/blob/master/.github/workflows/crowdin.yml))

simply configure `MOD_LANG_PATH` to point to your lang folder and configure `TRANSLATION_ZIP` to have the name of the zip on [dropbox](https://www.dropbox.com/scl/fo/q7u3idxz3edsytki8n6m4/h?rlkey=y14td00uvfhihpqhffuagmjtd&e=1&dl=0) (this is normally just `modid-author.zip`)

Will run automatically every day and can also be triggered manually.