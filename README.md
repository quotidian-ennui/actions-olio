# actions-olio

It's a gallimaufry of actions; it might even have been a melange; perhaps an olio is best because it's short and easy to spell.

Essentially this is a repo where I have actions that I share between my personal repositories. Feel free to use them, fork it, whatever. This is for scratching my own itches around github actions and trying out new things.

> Like the work of a short-order cook there's nothing particular unique about what I'm doing, it's a combination of other peoples actions. I'm just putting them together in a way that works for me.

Some of these actions may graduate to their own repos if they become more generally useful.

- I may (or may not) tag & release these actions en-masse
  - If I do tag then it'll be an explicit semver (v1.0.0 etc) with no additional tags like `@v1`, `@v1.1`.
  - Not that I don't enjoy the convenience that something like `@v1` gives me but I've seen far too many things _break_ because someone thought things were more compatible than they were...

## Action List

Not because they're that interesting, but I have made a documentation effort so you can evaluate whether you want to use them or not.

The source of the actions themselves are of course self-documenting :roll_eyes: (and you'll need to refer to them to see all the inputs + outputs).

<!-- README_GENERATOR_START -->
| Action | Description |
| -------- | ------------- |
| [commit-status-and-label](./commit-status-and-label/README.md) | Updates a commit associated with a SHA with a commit status. If there is an associated PR with that commit then add a label to the PR that reflects the commit status |
| [default-updatecli](./default-updatecli/README.md) | Execute updatecli with default configuration |
| [dependabot-merge](./dependabot-merge/README.md) | Merge dependabot updates to files that match a filter up to the corresponding update-type |
| [dismiss-dependabot-alerts](./dismiss-dependabot-alerts/README.md) | Dismiss dependabot alerts based on some configuration |
| [docker-image-builder](./docker-image-builder/README.md) | Builds a docker image and optionally pushes it to docker.io & ghcr.io if you provide the credentials for those registries. |
| [pr-or-issue-comment](./pr-or-issue-comment/README.md) | Updates an existing comment or creates a new comment on an issue/pull request. |
| [pr-trigger](./pr-trigger/README.md) | Create a standardised `pr-trigger` repository dispatch event |
| [repo-dispatch](./repo-dispatch/README.md) | Generates a repository dispatch event via _peter-evans/repository-dispatch_. |
| [semver-diff](./semver-diff/README.md) | Simple action to diff the changes between 2 semantic versions. This takes its inspiration from <https://github.com/fsaintjacques/semver-tool> which is a pure bash play on semver tooling. |
| [setup-java-gradle](./setup-java-gradle/README.md) | Because of the license change here to the gradle caching action: <https://github.com/gradle/actions> |
<!-- README_GENERATOR_END -->
