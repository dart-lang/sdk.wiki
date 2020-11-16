With the new Dart and Flutter joint release process, we have a new [Dart & Flutter Cherrypick Review and Approval Process](https://github.com/flutter/flutter/wiki/Flutter-Cherrypick-Process) in place.  This document is a supplement to the main process and describes the process and flow within the Dart team.

**Note**: This process applies to bugs and regressions.  Feature work is not considered for cherrypicking and will need to wait for the next release.

# The process
1. A issue is opened and triaged by subteam
1. Issue fixed in master
1. Issue verify in master
1. Engineer will check the CL merges cleanly to the destination branch.
1. Engineer will build and run the tests, and ensure that all tests are passing.
1. TL open a new issue (merge request issue for [beta][beta-template] or [stable][stable-template]) and notify TPM and bring issue to Scrum meeting to get approval. 

--The new issue should contain the following information:
       
       * Brief description of the problem
       * The reason for cherry pick and impact 
       * The destination branch (“merge-to-beta" or “merge-to-stable” label)
       * The “cherry-pick-review” label

7. If approved, Scrum team will apply the proper label (“cp-approved”) depending on the timing and the release, it will either:

       a) Go to the Dart/Flutter joint approval process
             Get final approval or denial (please see detail on the main process document)
       b) No more approval is needed

1. Dart EngProd team members will perform the merge and ensure it landed.
1. Dart EngProd team members will open issues to notify Flutter team to cherrypick the changes (Sample: https://github.com/flutter/flutter/issues/55575)

## Getting your changes ready for cherry pick

### Step 1

Resolve the issue and land it as a CL against the master branch. Validate that the issue was resolved in master.

### Step 2
Check that your CL merges cleanly to the stable branch (for beta, replace stable with beta):

```console
$ git fetch
$ git new-branch --upstream origin/stable cherry
$ git cherry-pick #HASH_FROM_MASTER_THAT_NEEDS_CHERRY_PICKING
```

### Step 3
Then, build and run the tests, and ensure that all tests are passing. 

If it does not merge cleanly please supply a patch by fixing merge conflicts locally and uploading a changelist (CL) by doing `git cl upload`, and link to the review in the merge request. The CL needs to be reviewed (`Code-Review: +1`) like any other CL but will be landed by a release engineer. Do not land it yourself!

### Step 4
Finally, please file an issue using the template.
* [merge to beta request template][beta-template]
* [merge to stable request template][stable-template]


[stable-template]: https://github.com/dart-lang/sdk/issues/new?title=[CP][stable+channel]%20Please%20add%20descriptive%20title%20for%20the%20pick%20here%20&labels=merge-to-stable,cherry-pick-review&body=%2A%2Acommit%28s%29+to+merge%2A%2A%3A+COMMIT-HASH%0A%0A%2A%2Amerge+instructions%2A%2A%3A+clean+merge+or+patch+CL%0A%0A%2A%2AWhat%20is%20the%20issue%2A%2A%3A+Brief+description+of+the+problem%0A%0A%2A%2AWhat%20is%20the%20fix%2A%2A%3A+Brief+description+of+the+fix%0A%0A%2A%2AWhy%20cherrypick%2A%2A%3A+Describe+the+reasons,+like+many+users+impacted,+or+serious+functional+issues,+for+example%0A%0A%2A%2ARisk%2A%2A%3A%0A%0A%2A%2ALink%20to%20original%20+issue(s)%2A%2A%3A%0A%0A%2Fcc+%40kevmoo+%40mit-mit+%40whesse+%40athomas+%40vsmenon+%40franklinyow%0A%0A--------%0AThank+you+for+filing+a+cherrypick+request%2C+please%3A%0A++%2A+fill+in+the+data+above%0A++%2A+set+a+milestone,+and+area+label+%28e.g.+area-dart2js+for+a+dart2js+fix%29,+and+”merge-to-stable”+label+%0A++%2A+attempt+to+do+the+merge+%28%60git+checkout+origin%2Fstable%3B+git+cherry-pick+HASH%60%29+to+ensure+the+merge+instructions+are+accurate.%0A++%2A+delete+this+comment+and+examples+%3A%29%0A%0AEXAMPLE+1%3A%0A%3E+%2A%2Acommit+to+merge%2A%2A%3A+a7e511f+%28Should+match+the+hash+in+the+title.+It%27s+OK+to+have+more+than+one+commit%2C+but+please+explain.%29%0A%3E%0A%3E+%2A%2Amerge+instructions%2A%2A%3A+merges+cleanly+in+%60origin%2Fstable%60%0A%3E%0A%3E+%2A%2Areason%2A%2A%3A+fixes+bug+with+nsm-forwarders+with+named+arguments.+Affects+customers+unit+tests+that+use+mockito.%0A%0AEXAMPLE+2%3A%0A%3E+%2A%2Acommit+to+merge%2A%2A%3A+a7e511f%0A%3E%0A%3E+%2A%2Amerge+instructions%2A%2A%3A+patch+%5BCL%2Fxyz%5D%28link%29+%28merge+had+conflicts%2C+CL+resolves+them%29.%0A%3E%0A%3E+%2A%2Areason%2A%2A%3A+fixes+bug+with+nsm-forwarders+with+named+arguments.+Affects+%3E+customers+unit+tests+that+use+mockito.


[beta-template]: https://github.com/dart-lang/sdk/issues/new?title=[CP][beta+channel]%20Please%20add%20descriptive%20title%20for%20the%20pick%20here%20&labels=merge-to-beta,cherry-pick-review&body=%2A%2Acommit%28s%29+to+merge%2A%2A%3A+COMMIT-HASH%0A%0A%2A%2Amerge+instructions%2A%2A%3A+clean+merge+or+patch+CL%0A%0A%2A%2AWhat%20is%20the%20issue%2A%2A%3A+Brief+description+of+the+problem%0A%0A%2A%2AWhat%20is%20the%20fix%2A%2A%3A+Brief+description+of+the+fix%0A%0A%2A%2AWhy%20cherrypick%2A%2A%3A+Describe+the+reasons,+like+many+users+impacted,+or+serious+functional+issues,+for+example%0A%0A%2A%2ARisk%2A%2A%3A%0A%0A%2A%2ALink%20to%20original%20+issue(s)%2A%2A%3A%0A%0A%2Fcc+%40kevmoo+%40mit-mit+%40whesse+%40athomas+%40vsmenon+%40franklinyow%0A%0A--------%0AThank+you+for+filing+a+cherrypick+request%2C+please%3A%0A++%2A+fill+in+the+data+above%0A++%2A+set+a+milestone,+and+area+label+%28e.g.+area-dart2js+for+a+dart2js+fix%29,+and+”merge-to-beta”+label+%0A++%2A+attempt+to+do+the+merge+%28%60git+checkout+origin%2Fbeta%3B+git+cherry-pick+HASH%60%29+to+ensure+the+merge+instructions+are+accurate.%0A++%2A+delete+this+comment+and+examples+%3A%29%0A%0AEXAMPLE+1%3A%0A%3E+%2A%2Acommit+to+merge%2A%2A%3A+a7e511f+%28Should+match+the+hash+in+the+title.+It%27s+OK+to+have+more+than+one+commit%2C+but+please+explain.%29%0A%3E%0A%3E+%2A%2Amerge+instructions%2A%2A%3A+merges+cleanly+in+%60origin%2Fbeta%60%0A%3E%0A%3E+%2A%2Areason%2A%2A%3A+fixes+bug+with+nsm-forwarders+with+named+arguments.+Affects+customers+unit+tests+that+use+mockito.%0A%0AEXAMPLE+2%3A%0A%3E+%2A%2Acommit+to+merge%2A%2A%3A+a7e511f%0A%3E%0A%3E+%2A%2Amerge+instructions%2A%2A%3A+patch+%5BCL%2Fxyz%5D%28link%29+%28merge+had+conflicts%2C+CL+resolves+them%29.%0A%3E%0A%3E+%2A%2Areason%2A%2A%3A+fixes+bug+with+nsm-forwarders+with+named+arguments.+Affects+%3E+customers+unit+tests+that+use+mockito.
