Contributing to boulder? Great, and thank you!

This page contains requirements and guidelines for boulder contributions.

# Patch Requirements
* We are currently accepting patches only for issues with Deployment or General Availability milestones. This does not apply to patches that contain only new tests, or improvements to existing tests, or documentation.
* All new functionality must be accompanied by tests.
* Boulder must implement the ACME specification as currently defined by [acme-spec](https://github.com/letsencrypt/acme-spec) master. If a spec change is required for boulder functionality, a patch to the spec must be submitted _and merged_ before boulder can implement.

# Review Requirements
* All boulder patches require approval from two reviewers. This does not apply to patches that contain only new tests, or improvements to existing tests.
* New commits pushed to a branch invalidate previous reviews. In other words, two reviewers must give positive reviews of a branch after its most recent pushed commit.
* You cannot review your own code.
* If a branch contains commits from multiple authors, it needs two reviewers who are not authors of commits on that branch.
* If a branch contains updates to files in the Godeps/ directory, the author is responsible for running tests in all updated dependencies, and commenting in the review thread that they have done so. Reviewers must not approve reviews that have changes in Godeps/ but lack a comment about tests.
* Review changes to or addition of tests just as rigorously as you review code changes. Consider: Do tests actually test what they mean to test? Is this the best way to test the functionality in question? Do the tests cover all the functionality in the patch, including error cases?

# Patch Guidelines
* Please include helpful comments. No need to gratuitously comment clear code, but make sure it's clear why things are being done.
* Include information in your pull request about what you're trying to accomplish with your patch.
* Do not include `XXX`s or naked `TODO`s. Use the formats:
```
// TODO(<email-address>): Hoverboard + Time-machine unsupported until upstream patch.
// TODO(Issue #<num>): Pending hoverboard/time-machine interface.
```

# Review Guidelines

