# Ask for a review in Revik

Sends the website you built to a person, and passes when they approve exactly that build. Your build runs where it runs now. [Revik](https://revik.app) only gets the result.

## Use it

1. In Revik, make a key for your repository under **Settings**, **Agents**. Save it in GitHub as a repository secret with the name `REVIK_KEY`.
2. Add `.github/workflows/review.yml`:

```yaml
name: Review
on: pull_request

permissions:
  contents: read
  pull-requests: write

# A new push replaces the one that is still waiting.
concurrency:
  group: review-${{ github.ref }}
  cancel-in-progress: true

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: silvandiepen/revik-action@v1
        with:
          key: ${{ secrets.REVIK_KEY }}
          folder: dist
          target: my-site
          reviewer: member_7
```

Your reviewer ID is in the first request that you see with a new key. Without a reviewer, someone in the workspace has to choose one first.

## What happens

- The first push makes a review, with a link on the pull request. The next one becomes a new version of it.
- The check fails until someone approves. Run the job again after the decision and it passes.
- With `wait: 30` it waits up to 30 minutes for the answer. GitHub counts those minutes.
- It compares every file with what was approved. A build that comes out different each time needs a new approval each time.
- Revik removes a build 24 hours after the decision. Run the job after that and it asks again.
- A pull request from a fork doesn't get your key, so its check fails.

## Inputs

| Input | |
| --- | --- |
| `key` | The agent key, from a secret. Needed. |
| `folder` | The folder with the built website. Needed. |
| `target` | What the approval is for, such as the name of the site. Needed. |
| `question` | What the reviewer has to answer. |
| `action` | What an approval permits. `publish` unless you say otherwise. |
| `context` | What the reviewer needs to know. |
| `entry` | The page it opens with. `/index.html` unless you say otherwise. |
| `spa` | `true` when every unknown address opens the entry page. |
| `reviewer` | The ID of the member who decides. |
| `wait` | How many minutes to wait for the decision. |
| `github-token` | Writes the link on the pull request. Needs the permission `pull-requests: write`. |

## Outputs

`review-id`, `version-id`, `review-url` and `state`, which is `approved`, `pending`, `changes_requested` or `rejected`.

## More

- [How it works, also in other CI](https://revik.app/developers/ci)
- [Support](https://revik.app/support)

`revik.mjs` is the script from revik.app in one file. It needs Node.js 20 or newer, which GitHub's own runners have.
