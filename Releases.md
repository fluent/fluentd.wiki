
|Version|Release|End of Life|
|---|---|---|
|1.11.4|October 14, 2020||
|1.11.3|September 30, 2020||
|1.11.2|August 5, 2020||
|1.11.1|June 23, 2020||
|1.11.0|June 4, 2020||
|1.10.4|May 12, 2020||
|1.10.3|May 2, 2020||
|1.10.2|April 15, 2020||
|1.10.1|April 3, 2020||
|1.10.0|March 24, 2020||
|0.14.25|November 30, 2017|T.B.D.|
|0.14.24|November 25, 2017|T.B.D.|
|0.12.42|December 15, 2017|EOL|
|0.12.41|November 16, 2017|EOL|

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

  ```sh
  $ bundle exec rake build:all
  $ bundle exec rake release
  $ gem push pkg/fluentd-x.y.z-x64-mingw32.gem
  $ gem push pkg/fluentd-x.y.z-x86-mingw32.gem
  $ gem push pkg/fluentd-x.y.z-x64-mingw-ucrt.gem
  ```

## Post a blog article

 * [Fluentd Blog](https://www.fluentd.org/blog/)
   * e.g.) https://www.fluentd.org/blog/fluentd-v1.12.3-has-been-released
 * Send a pull request to https://github.com/fluent/fluentd-website/ to post a new article
   * e.g.) https://github.com/fluent/fluentd-website/pull/139

## Release new Fluentd Docker image & daemonset for Kubernetes

HowTo:

  * https://github.com/fluent/fluentd-docker-image/blob/master/MAINTAINING.md
  * https://github.com/fluent/fluentd-kubernetes-daemonset/blob/master/MAINTAINING.md
