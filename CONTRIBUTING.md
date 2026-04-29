# Contributing a package to the SL registry

## Submitting a package

1. **Build your bundle**
   ```bash
   sl bundle mylib.sl -o mylib.slb
   ```

2. **Host it permanently** — a GitHub release asset is the recommended approach:
   - Create a repo for your package
   - Go to Releases → New release → attach the `.slb` file
   - Copy the direct download URL (right-click the asset → Copy link)

3. **Open a pull request** adding your entry to `packages.json`:
   ```json
   "mylib": {
     "url": "https://github.com/you/mylib/releases/download/v0.1.0/mylib.slb",
     "version": "0.1.0",
     "description": "One clear sentence describing what it does",
     "author": "your-github-username",
     "namespaces": ["mylib"]
   }
   ```

4. **PR checklist**
   - [ ] `sl install <your-url>` works on a clean machine
   - [ ] At least one `.sl` example file showing usage in your repo
   - [ ] Description is one clear sentence
   - [ ] URL points to a pinned release, not a branch (branches change)
   - [ ] Namespace name doesn't clash with stdlib (`math`, `strings`, `arrays`, `io`, `convert`)

## Updating a package

Open a PR changing the `url` and `version` fields.
Don't change the package name — that would break existing user installs.

## Package guidelines

- Keep namespaces focused — one namespace per package where possible
- Namespace name should match package name
- Don't shadow stdlib names
- Packages must install cleanly with no extra steps beyond `sl install`
