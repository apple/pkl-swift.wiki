## Pre-release
1. Add release notes to `docs/modules/ROOT/pages/CHANGELOG.adoc`
1. Change version in `docs/antora.yml`
1. Change version in `docs/modules/ROOT/partials/component-attributes.adoc`
1. Change version in `VERSION.txt`
1. Commit message: "Prepare x.y.z release"
1. If new minor release: Submit PR and merge approved PR into the main branch
1. If new patch release: Submit PR and merge approved PR into the release branch

## Release
1. If a new minor version, create a release branch
    1. `git checkout -b release/x.x`
    1. push to origin
1. Otherwise, merge changes into release branch
    1. `git checkout release/x.x`
    1. `git merge --ff-only main`
    1. push to origin
1. Commit and create two tags. Make sure the tag does not have a "v" prefix.
   ```
   git tag -a x.y.z -m "Release version x.y.z"
   git tag -a pkl.swift@x.y.z -m "Release of x.y.z Pkl package"
   ```
1. Push to apple/pkl-swift

   These instructions assume that the apple/pkl-swift remote is called "upstream". 
   ```
   git push upstream refs/tags/x.y.z
   git push upstream refs/tags/pkl.swift@x.y.z
   ```
1. Wait for CI job to finish
1. If patch release, create a PR to cherry-pick changes into main branch (to port changelog)