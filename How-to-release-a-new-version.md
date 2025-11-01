1. Update config.json:

```diff
{
  "versions": {
+   "2.2.6": {
-   "2.2.4": {
      "tags": [
        "latest",
        "2",
        "2.2"
      ]
    },
+   "2.2.4": {},
    "2.2.2": {},
    "2.2.0": {},
    "2.0.14": {
      "tags": [
        "2.0"
      ]
    },
 
```

2. Update .github/workflows/22x.yml:

```diff
    strategy:
      matrix:
        nim-version:
+         - 2.2.6
          - 2.2.4
          - 2.2.2
          - 2.2.0
```

3. Commit, merge to master, and push with tags:

```bash
$ git add .
$ git commit -m "Add 2.2.6."
$ git checkout master
$ git merge develop
$ git tag 2.2.6
$ git push --all && git push --tags
```