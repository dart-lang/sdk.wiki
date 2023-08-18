Cherry-picking is the process of selecting and merging an existing bug fix from our main development branch into a release branch (e.g. from `main` to `beta` or `stable`) for inclusion into the next hotfix release.

With the Dart and Flutter joint release process, we're using a combined [Dart & Flutter Cherrypick Review and Approval Process](https://github.com/flutter/flutter/wiki/Flutter-Cherrypick-Process). This document is a supplement to the main process and describes the process and flow within the Dart team.

**Note**: This process applies to bugs and regressions. Feature work is not considered for cherry picking and will need to wait for the next release.

## Notice a cherry-pick is required

Resolve the issue and land the fix on the main branch along with tests to
confirm whether the issue was in fact fixed. Identity whether the latest beta
and stable releases contain the issue and judge whether the fix should be
backported. Two changelists may be required if both channels are affected.

## How to cherry-pick a changelist

Cherry-pick your changelist's commit onto a new branch targeting beta or stable:

```console
$ git fetch
$ git new-branch --upstream origin/stable cherry    # or origin/beta
$ git cherry-pick --edit $commit
$ $EDITOR CHANGELOG.md     # stable only, see below
```

Update the commit message accordingly:

1. Add a `[beta]` or `[stable]` gerrit hashtag at the start of the first line.
2. Rename the `Reviewed-on` field to `Cherry-pick` to link to the original
   changelist being cherry-picked.\
3. Add a temporary `Cherry-pick-approval` field to be filled in later.
4. Remove the conflicting fields `Change-id`, `Commit-queue`, `Reviewed-by` that
   are not true of the new changelist.

E.g.:

```
[stable] Fix foo crash.

Avoid foo doing bar instead.

Add reproducing test case.

Bug: https://github.com/dart-lang/sdk/issues/12345678
Cherry-pick: https://dart-review.googlesource.com/c/sdk/+/12345678
Cherry-pick-approval: TBA
```

## Changelog

Stable cherry-picks [must have CHANGELOG.md entries](Gerrit-Submit-Requirements#changelog) explaining the changes. The release engineers don't have your full context and rely on this information.

Beta releases don't have changelog entries.

If the `CHANGELOG.md` does not already have a section for the next stable hotfix, add such a section and increase the patch number (e.g. `3.0.4` -> `3.0.5`) without a date. If a section has a release date, it has already been released and should not be modified. The date will be added when the stable release is authored and it is decided when the release will be published.

```markdown
## 3.0.5

This is a patch release that:

- Fixes all bugs in the Dart SDK (issue [#123456])

[#123456]: https://github.com/dart-lang/sdk/issues/123456

## 3.0.4 - 2023-06-07

This is a patch release that:

...
```

Link to your cherry-pick request as subsequently filed below. You can upload the changelist again with the final link once the github issue has been filed. The cherry-pick request on github is often more useful for users than the original bug, since it explains the rationale concisely and links to the underlying bug for more information.

If the cherry-pick is infrastructure only and is invisible to users, the `Changelog-Exempt: ...` footer exempts the change from the changelog requirement.

## Uploading the cherry-pick changelist

Upload the changelist to gerrit for approval:

```console
git cl upload
```

Trigger a commit queue dry run and add any appropriate try builders to confirm
the fix is correct.

## Request cherry-pick approval

Request approval for releasing the fix to beta/stable using
this [cherry-pick to beta/stable request template][cherry-pick-template]:

* Brief description of the problem.
* The reason for cherry pick, user impact, and a brief risk assessment
  (low/medium/high).
* Link to the changelist.
* The `cherry-pick-review` label.

Edit the changelist's commit message with a link to the cherry-pick request and
close it upon the changelist landing:

```
Cherry-pick-approval: https://github.com/dart/sdk/issues/56781234
Fixes: https://github.com/dart/sdk/issues/56781234
```

Send the changelist for review. Await the appropriate consensus and approval via the
`cherry-pick-approved` for them or any OWNER to review the changelist.

## Submitting the cherry-pick

Once the cherry-pick issue is approved and the changelist is reviewed, the 
cherry-pick author will submit it to the commit queue. The tryjobs will compare 
the test results with the previous commit on the beta/stable branch and fail if 
any regressions are introduced. If any regressions must be introduced, or the 
try builders don't work on the older beta/stable code, then bypass the commit queue 
by force submitting.

The release engineers will apply the `cherry-pick-merged` label and the cherry-pick 
will be automatically bundled into the next hotfix release of beta/stable and no 
further actions are required.

Once the cherry-pick has landed in a hotfix release, the release engineering team
will close the cherry-pick issue.

[cherry-pick-template]: https://github.com/dart-lang/sdk/issues/new?assignees=mit-mit%2Cwhesse%2Cathomas%2Cvsmenon%2Citsjustkevin&labels=cherry-pick-review&template=2_cherry_pick.yml&title=%5BCP%5D+%3Ctitle%3E

## Cherry-picking a commit in a dependency

If you need to cherry pick a single commit (here `$commit-to-cherry-pick`) in a dependency (here `third-party/pkg/pub`) to a release-channel (here `beta`).

First in the SDK checkout, find the current revision at the release branch:

```
dart-sdk/sdk/ > git checkout beta && git pull
dart-sdk/sdk/ > gclient getdep -r sdk/third_party/pkg/pub
a3f8b2fd36ec432450caf907474a02023ef3e44e
```

Now in a clone of the dependency, create a cherry-pick on a new branch, and push it to the origin repo:
```
pub/ > git checkout -b cherry-pick a3f8b2fd36ec432450caf907474a02023ef3e44e
pub/ > git cherry-pick $commit-to-cherry-pick
pub/ > git push -u origin cherry_pick:cherry_pick
pub/ > git rev-parse HEAD
6d1857c84cfb8a014aefedaf2d453214bf5ddb96 # <-- this is the revision we want to move to.
```

Wait a little while for the change to be mirrored to [dart.googlesource.com](https://dart.googlesource.com/).

Now, go back to the SDK checkout, create a bump-commit and a CL that moves the release-channel to the new commit using the manage-deps tool:

```
dart-sdk/sdk/ > tools/manage_deps.dart bump third_party/pkg/pub --target=6d1857c84cfb8a014aefedaf2d453214bf5ddb96
```

Update the CL to be relative to the release-channel:

```
dart-sdk/sdk/ > git branch --set-upstream-to=origin/beta
dart-sdk/sdk/ > git cl upload
```

This CL can be used in the cherry-pick flow above. Remember to mark it active for review.

After the CL has been merged we need to ensure that the cherry-picked commit on the dependency gets merged into the protected branch (here `main`). Otherwise there is a risk it will be GC'ed.

The following commands should create such a merge. (Inspired by https://stackoverflow.com/questions/47670237/how-to-merge-a-branch-into-master-without-changes)
```
pub/ > git merge origin/main -sours # Create a merge commit with the protected branch and the cherry pick as parents.
Merge made by the 'ours' strategy.
pub/ > git rev-parse HEAD # Find the current commit ID
b6cfdcfedfdda95b1d4d08d93a325fbecc6a7e5b
pub/ > git reset origin/main --hard # Reset worktree to be as on main
HEAD is now at ....
pub/ > git reset --soft b6cfdcfedfdda95b1d4d08d93a325fbecc6a7e5b # Make the branch point to the merge
pub/ > git ci --amend -a --no-edit # Update the merge commit to have no changes relative to main.
```

Now create a PR for this merge, and make sure to "merge" instead of "squash" it (you might have to temporarily change repo settings to do this).