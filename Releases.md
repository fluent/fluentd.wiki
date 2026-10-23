* The contents of each release: [CHANGELOG](https://github.com/fluent/fluentd/blob/master/CHANGELOG.md)
* The supported versions: [SECURITY](https://github.com/fluent/fluentd/blob/master/SECURITY.md)

# How to release Fluentd

## Create PR
  * Add entry CHANGELOG.md
  * Bump version lib/fluent/version.rb
  * Update `Supported Versions` in [SECURITY.md](https://github.com/fluent/fluentd/blob/master/SECURITY.md) when major or minor version (x or y in x.y.z) is updated
  * Commit with message "vX.Y.Z"
  * Example: [v1.12.4](https://github.com/fluent/fluentd/commit/b6e76c09d60ee866de6470f2bdd2551e7c8591d3)

## Rebase and merge PR

  * Do not merge commit (Want to refer changelog entries in specific tag - git log v1.12.4)
    * [Rebase and merge](https://docs.github.com/en/github/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#rebase-and-merge-your-pull-request-commits)
    * Use it from pull down menu

## Release gem files

**Note: You need to use Ruby v3.1 or later to generage gems (since v1.14.4).**

**Note: You don't need a Windows environment to build the gems for MinGW since it just changes the dependencies.**

  ```bash
  bundle exec rake build:all
  bundle exec rake release
  gem push pkg/fluentd-x.y.z-x64-mingw32.gem
  gem push pkg/fluentd-x.y.z-x86-mingw32.gem
  gem push pkg/fluentd-x.y.z-x64-mingw-ucrt.gem
  gem push pkg/fluentd-x.y.z-aarch64-mingw-ucrt.gem
  ```

## Create release

  * Select the tag in [tags](https://github.com/fluent/fluentd/tags).
  * Select `Create release from tag`.
  * Copy the content from `CHANGELOG.md`.
  * Add `Contributors to this release (Alphabetical order)` section.

## Post a blog article

 * [Fluentd Blog](https://www.fluentd.org/blog/)
   * e.g.) https://www.fluentd.org/blog/fluentd-v1.12.3-has-been-released
 * Send a pull request to https://github.com/fluent/fluentd-website/ to post a new article
   * e.g.) https://github.com/fluent/fluentd-website/pull/139

## Release new Fluentd Docker image & daemonset for Kubernetes

HowTo:

  * https://github.com/fluent/fluentd-docker-image/blob/master/MAINTAINING.md
  * https://github.com/fluent/fluentd-kubernetes-daemonset/blob/master/MAINTAINING.md
