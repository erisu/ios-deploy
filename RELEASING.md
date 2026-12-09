## 1. Increment the version

Use the npm version command to increment. The command signature looks like:

```zsh
npm version <major|minor|patch|prepatch>
```

**Bumping for Major Release:**

```zsh
npm version major
```

**Bumping for Major Release:**

```zsh
npm version minor
```

**Bumping for Patch Release:**

```zsh
npm version patch
```

## 3. Store Updated Version

Storing the updated version as a variable which will be used in later commands.

```zsh
$PKG_VER=${$(npm pkg get version)//\"/}
```

## 2. Commit Updated Version

After reviewing and approving the changes in `git diff`, run the following commands:

```zsh
git add .
git commit -m "chore(release): bump version to ${PKG_VER}"
```

## 3. Tag a version

```
git tag $PKG_VER
```

## 4. Push version and tag

```
git push origin master
git push origin $PKG_VER
```

## 5. Publish to npm

```
npm publish
```

## 6. Publish to Homebrew

```
brew bump-formula-pr --url="https://github.com/ios-control/ios-deploy/archive/${PKG_VER}.tar.gz" ios-deploy
```

## 7. Post Release

```zsh
npm version prepatch
git add .
git commit -m "chore(post-release): bump version to ${$(npm pkg get version)//\"/}"
git push origin master
```
