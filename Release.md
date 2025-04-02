The RedCap gear will `pip install --upgrade` this repository, with the intent that the version of this library is not capped to the version installed on Dockerfile creation.

Previously, because versioning was done manually, any changes on the `main` branch would not be incorporated when upgrading, since the version did not change. Now, we have moved to automatic versioning, and any new changes will cause the version string to increment from the previous tag:

<details>
<summary>Example</summary>

```
1.0.3 -> some change pushed -> 1.0.4.dev1+g03d6298
```
</details>

This is enough for pip to realize this new version should be installed, but best practice would be to clean this up to the next patch release (in this case 1.0.4). To do this, run `git tag <version>`, and then push it to this repository (`git push <this-remote> <version>`).