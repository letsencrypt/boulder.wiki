Contributing to boulder? Great, and thank you!

This page contains requirements and guidelines for boulder contributions.

# Patch Requirements
* We are currently accepting patches only for issues with Deployment or General Availability milestones. This does not apply to patches that contain only new tests, or improvements to existing tests.
* All new functionality must be accompanied by tests.
* Boulder must implement the ACME specification as currently defined by [acme-spec](https://github.com/letsencrypt/acme-spec) master. If a spec change is required for boulder functionality, a patch to the spec must be submitted _and merged_ before boulder can implement.

# Review Requirements
* Review changes to or addition of tests just as rigorously as you review code changes. Consider: Do tests actually test what they mean to test? Is this the best way to test the functionality in question?

# Patch Guidelines
* Please include helpful comments. Most code should be written clearly enough that it doesn't require comments, but where this is not possible please clarify with comments.
* Include information in your pull request about what you're trying to accomplish with your patch.

# Review Guidelines

