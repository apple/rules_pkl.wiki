== Prerequisites

* CI main builds are green
* Update `pkl/private/constants.bzl` with the new version and the new SHAs
* Update `pkl/repositories.bzl` with the new default version
* Update `MODULE.bazel` with the new version(s)
* You can run `bazel run @rules_pkl_deps//:outdated` to check for outdate versions
* Run `bazel run @unpinned_rules_pkl_deps//:pin` to update the maven lock file
* Create a PR targeting `main` with the message `Add Pkl X.Y.Z and make it the default version` and merge