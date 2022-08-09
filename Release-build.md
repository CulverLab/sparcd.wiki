1. Delete [Release Build (with tag `latest`)](https://github.com/CulverLab/sparcd/releases/tag/latest) on GitHub
2. Reset `latest` tag
3. Push `latest` tag
4. Go to [Actions](https://github.com/CulverLab/sparcd/actions) and ensure that build succeeds

```bash
git tag --force latest
git push --tags --force
```