# Updating the Whereby SDK fork

The app uses a fork of the Whereby iOS SDK: `https://github.com/appswithlove/whereby-ios-sdk`
(upstream: `https://github.com/whereby/ios-sdk`).

**Why a fork?** SwiftPM derives a package's identity from the last part of its URL. Upstream is
called `ios-sdk`, the same as the Datatrans SDK (`datatrans/ios-sdk`), and SwiftPM refuses to
resolve two packages with the same identity. The fork has a unique name and is otherwise an
unchanged mirror.

**Rule:** never commit our own changes to the fork. It must stay identical to upstream.

## Updating to a new upstream release

1. **Sync the branch.** On GitHub open the fork, click **Sync fork**, then **Update branch**.

2. **Copy the tags.** *Sync fork* does not copy tags, and SwiftPM resolves versions by tag, so
   without this step the new version is invisible to the app.

   ```bash
   git clone git@github.com:appswithlove/whereby-ios-sdk.git && cd whereby-ios-sdk
   ```

   ```bash
   git remote add upstream https://github.com/whereby/ios-sdk.git && git fetch upstream --tags
   ```

   ```bash
   git push origin --tags
   ```

   If you already have a clone with the `upstream` remote, only run `git fetch upstream --tags`
   and `git push origin --tags`.

3. **Verify.** The tag must exist in the fork and point to the same commit as upstream
   (replace `X.Y.Z`):

   ```bash
   git ls-remote --tags origin X.Y.Z && git ls-remote --tags upstream X.Y.Z
   ```

4. **Update the app.** In Xcode: *File > Packages > Update to Latest Package Versions*
   (or raise the minimum version of `WherebySDK` in the project if the new release is a new major
   version). Build, then commit the changed `Package.resolved`.
