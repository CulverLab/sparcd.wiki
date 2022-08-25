1. Delete [Release Build (with tag `latest`)](https://github.com/CulverLab/sparcd/releases/tag/latest) on GitHub
2. Reset `latest` tag
    ```bash
    git tag --force latest
    ```
3. Push `latest` tag
    ```bash
    git push --tags --force
    ```
4. Go to [Actions](https://github.com/CulverLab/sparcd/actions) and ensure that build succeeds
5. Download the JAR files and test that they work

(TODO: Add instructions for doing the above steps with a GitHub Codespace)