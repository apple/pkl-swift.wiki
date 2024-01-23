## Pre-release
1. Add release notes to `docs/modules/ROOT/pages/CHANGELOG.adoc`
1. Change version in `docs/antora.yml`
1. Change version in `VERSION.txt`
1. Commit message: "Prepare x.x.x release"
1. Submit PR and merge approved PR into the main branch

## Release
1. Commit and create a tag. Make sure the tag does not have a "v" prefix.
   ```
   git commit -m "Prepare <version> release"
   git tag -a <VERSION> -m "Release version <VERSION>"
   ```
1. Push to upstream
   ```
   git push --follow-tags
   ```