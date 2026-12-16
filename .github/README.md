A copy of [actualbudget/actual](https://github.com/actualbudget/actual) that we use to test
[Docmunk](https://github.com/PaloAlto/docmunk). Docmunk reads this repository's code to write and
update a help center for Actual Budget, and its bots open the same release of the app:

**https://actual.products.stage.docmunk.com** (office network or VPN; one password, in the secret
`docmunk-stage/actual-password`)

Actual's own README is [README.md](../README.md).

## Update the code

The copy does not follow Actual by itself. To bring in Actual's latest release:

1. Open the **Actions** tab of this repository.
2. Choose **Follow upstream** in the list on the left.
3. Press **Run workflow**, leave the branch as `master`,
4. Press the green **Run workflow**.

The run takes a few minutes. It:

1. takes the code of the latest release of `actualbudget/actual`;
2. copies that release's own image from Docker Hub to stage's registry;
3. pushes the code to `master` here, as one commit named "Follow actualbudget/actual to …",
   whose message links the release's notes;
4. points stage at that image, and restarts the app there.

Docmunk sees the push, reads what changed, and proposes edits to the help center, on stage and on
prod. So the code Docmunk reads and the app its bots open are always the same release.

It follows releases, about one a month, and not `master`: a release is what Actual's users run.
When Actual has no newer release, the run changes no code and only restarts the app. The budget on
stage and its password stay as they are across a run.

## What not to change here

Each run replaces every file outside `.github` with Actual's own. A change made here to Actual's
code is gone after the next run. This folder, `.github`, is ours and stays: this README and the
workflow in `workflows/follow-upstream.yml`.

## When a run fails

Open the failed run on the Actions tab to see which step stopped.

- **Take the latest release's code** or **Copy the release's image:** the release is not all there
  yet, or Docker Hub refused the copy. Nothing here changed; run it again later.
- **Push the code:** someone pushed to `master` during the run. Run it again.
- **Sign in to AWS** or **Roll the app on stage:** the stage side is off. How the app is hosted,
  and the role this workflow uses, are in Docmunk's
  [`docs/hosting.md`](https://github.com/PaloAlto/docmunk/blob/main/docs/hosting.md#test-products).

Running it again is always safe: it goes on from where the last run stopped.
