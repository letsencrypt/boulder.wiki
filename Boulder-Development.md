Contributing to boulder? Great, and thank you!

This page contains requirements and guidelines for boulder contributions.

# Patch Requirements
* All new functionality must be accompanied by tests.
* Boulder must implement the ACME specification as currently defined by [acme-spec](https://github.com/letsencrypt/acme-spec) master. If a spec change is required for boulder functionality, a patch to the spec must be submitted _and merged_ before boulder can implement.
* All patches must meet the deployability requirements listed below.

# Review Requirements
* All boulder patches require approval from two reviewers. Exception: Patches that contain only changes to tests, documentation, and/or comments can be merged with approval from one reviewer.
* Pull requests from current master into the 'staging' branch can be merged without review. This is because any code in master has already been through the normal code review process. Similarly, pull requests from the current 'staging' branch into the 'release' branch can be merged without review. Pull requests into 'staging' or 'release' that aren't directly from master require the normal code review process. 
* New commits pushed to a branch invalidate previous reviews. In other words, two reviewers must give positive reviews of a branch after its most recent pushed commit.
* You cannot review your own code.
* If a branch contains commits from multiple authors, it needs two reviewers who are not authors of commits on that branch.
* If a branch contains updates to files in the Godeps/ directory, the author is responsible for running tests in all updated dependencies, and commenting in the review thread that they have done so. Reviewers must not approve reviews that have changes in Godeps/ but lack a comment about tests.
* Review changes to or addition of tests just as rigorously as you review code changes. Consider: Do tests actually test what they mean to test? Is this the best way to test the functionality in question? Do the tests cover all the functionality in the patch, including error cases?
 * Are there new RPCs or config fields? Make sure the patch meets the Deployability rules below.

# Patch Guidelines
* Please include helpful comments. No need to gratuitously comment clear code, but make sure it's clear why things are being done.
* Include information in your pull request about what you're trying to accomplish with your patch.
* Do not include `XXX`s or naked `TODO`s. Use the formats:
```
// TODO(<email-address>): Hoverboard + Time-machine unsupported until upstream patch.
// TODO(Issue #<num>): Pending hoverboard/time-machine interface.
```

# Deployability

We want to ensure that a new Boulder revision can be deployed to the currently running Boulder production instance without requiring config changes first. We also want to ensure that during a deploy, services can be restarted in any order. That means two things:

## Good zero values for config fields

Any newly added config field must have a usable [zero value](https://tour.golang.org/basics/12). That is to say, if a config field is absent, Boulder shouldn't crash or misbehave. If that config file names a file to be read, Boulder should be able to proceed without that file being read.

Note that there are some config fields that we want to be a hard requirement. To handle such a field, first add it as optional, then file an issue to make it required after the next deploy is complete.

In general, we would like our deploy process to be: deploy new code + old config; then immediately after deploy the same code + new config. This makes deploys cheaper so we can do them more often, and allows us to more readily separate deploy-triggered problems from config-triggered problems.

## Flag-gated RPCs

When you add a new RPC to a Boulder service (e.g. `SA.GetFoo()`), all components that call that RPC should wrap those calls in some flag. Generally this will be a boolean config field `UseFoo`. Since `UseFoo`'s zero value is false, a deploy with the existing config will not call `SA.GetFoo()`. Then, once the deploy is complete and we know that all SA instances support the `GetFoo()` RPC, we do a followup config deploy that sets `UseFoo()` to true.

# Dependencies

We vendorize all our dependencies using `godep`. Vendorizing means we copy the contents of those dependencies into our own repo. This has a few advantages:
  - If the remote sites that host our various dependencies are unreachable, it is still possible to build Boulder solely from the contents of its repo.
  - The versions of our dependencies can't change out from underneath us.

Note that this makes it possible to edit the local copy of our dependencies rather than the upstream copy. Occasionally we do this in great emergencies, but in general this is a bad idea because it means the next person to update that dependency will overwrite the changes.

Instead, it's better to contribute a patch upstream, then pull down changes. For dependencies that we expect to update semi-regularly, we create a fork in the letsencrypt organization, and vendorize that fork. For such forked dependencies, make changes by submitting a pull request to the letsencrypt fork. Once the pull request is reviewed and merged, (a) submit the changes as an upstream pull request, and (b) run `godep` to update to the latest version in the main Boulder. There are two advantages to this approach:
  - If upstream is slow to merge for any reason, we don't have to wait.
  - When we make changes, our first review is from other Boulder contributors rather than upstream. That way we make sure code meets our needs first before asking someone else to spend time on it.

When vendorizing dependencies, it's important to make sure tests pass on the version you are vendorizing. Currently we enforce this by requiring that pull requests containing a dependency update include a comment indicating that you ran the tests and that they succeeded, preferably with the command line you run them with.

# Merging

Our GitHub settings require that a branch be up-to-date with master and have passing tests before it can merge. That means, if there are two pending pull requests, and you merge one, the other pull request is immediately out of date, and someone needs to hit the "Update branch" button, which merges in master and re-runs tests. In general, we don't bother to hit "Update branch" until the code is fully reviewed and ready to merge. This avoids excessive merge commits in the git log. It's the responsibility of the second reviewer to hit the "Update branch" button, wait for tests to pass, and hit "Merge" once that happens.

However, when a branch has conflicts, it is the submitter's responsibility to manually merge and resolve those conflicts. The GitHub UI for a branch with conflicts looks very similar to the UI for a branch that is merely out of date with master, so check carefully. Both have a greyed out merge button.

When we get pull requests from branches outside of the Boulder repository, e.g. from a contributor's own fork, the "Update branch" button is unavailable. In those cases, once review is complete, ask the contributor to merge latest master into their branch, and merge their branch once tests pass. Keep in mind that any other branches merged in the meantime will require the outside contributor to merge master once again, so you can speed things up by considering the order of merges.