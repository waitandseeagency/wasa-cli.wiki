The publish process uses [standard-version](https://github.com/conventional-changelog/standard-version)

1. `npm i -g standard-version`
2. `standard-version --prerelease beta` (the flags beta can change)
3. `git push --follow-tags origin master && npm publish`