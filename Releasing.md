1. Use `make build` to create a local tag
2. Test the image from 1. locally
3. Update `Makefile`, `CHANGELOG.md` and `README.md` to the new version
4. Use `make publish` to publish
5. `git tag v<new version number>`
6. `git push && git push --tags`