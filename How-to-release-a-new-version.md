1. Update config.json:

```diff
{
  "versions": {
+   "2.2.6": {
+     "tags": [
+       "latest",
+       "2",
+       "2.2"
+     ]
+   },
+   "2.2.4": {},
-   "2.2.4": {
-     "tags": [
-       "latest",
-       "2",
-       "2.2"
-     ]
-   },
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