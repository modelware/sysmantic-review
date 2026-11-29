# Sysmantic Review

Semantic review of SysML v2 pull requests. On every pull request, [Sysmantic](https://www.modelware.io/sysmantic)
comments a summary of what changed in the model (elements added, removed, renamed, moved or
changed, problems introduced or fixed, requirement verdicts that changed) with a link to a review
page. The page shows each change in the views it affects and its text, and the comments you write
there are published to the pull request as one review.

## Use

Add `.github/workflows/semantic-review.yml` to a repository with SysML v2 or KerML models:

```yaml
name: Semantic Review
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: write }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: modelware/sysmantic-review@v1
```

The checkout needs the history (`fetch-depth: 0`) to compare the pull request with where it
branched off.

## Inputs

| Input | Default | |
|---|---|---|
| `license` | none | A Sysmantic Professional licence key, for private repositories: `license: ${{ secrets.SYSMANTIC_LICENSE }}`. Public repositories on github.com are free. |
| `version` | `latest` | The Sysmantic version to install, such as `0.4.0`. |
| `token` | `github.token` | The token that comments on the pull request. |

The output `page-url` is the review page's address.

## More

- [Sysmantic](https://www.modelware.io/sysmantic): editions and Sysmantic Professional
- [The manual](https://github.com/modelware/sysmantic/blob/main/MANUAL.md): reviewing a pull request in
  VS Code, in a browser and in CI, including GitLab
