This list is notes for developers about fixes which should be done for v0.14 release.

These sections are ordered with consideration about dependency for each items.

## Engine

* enforce to use `router.emit` ([pull/883](https://github.com/fluent/fluentd/pull/883))
  * https://github.com/fluent/fluentd/commit/8abdd4ab107a6e188e0c455af7ca736341a96118

## MessagePack

* Check message handling between v0.12(msgpack v0.5) and v0.14(msgpack v0.7)

## Configuration

* add methods for section.rb for development/debugging ([pull/834](https://github.com/fluent/fluentd/pull/834))
  * https://github.com/fluent/fluentd/commit/8d06747c9f28a56cd9b94d7a0650e94d4f28e971
* add tests for sections about reserved fields ([pull/835](https://github.com/fluent/fluentd/pull/835))
  * https://github.com/fluent/fluentd/commit/68b3758776a85af833de00af403f75f84ff343cc
* fix for how to overwrite subsection definitions in subclasses ([pull/844](https://github.com/fluent/fluentd/pull/844))
  * https://github.com/fluent/fluentd/commit/da4f7f613dbd43be41ac66c7f59d787c670f055c
  * This fix is NOT enough correct about code, and doesn't have good tests
  * But current behavior is wrong
  * https://github.com/fluent/fluentd/commit/bf21a72bfb6a158124c5dfc45a8606c1937db9c2
* fix formatting for dumping configuration to v1 syntax ([pull/867](https://github.com/fluent/fluentd/pull/867))
  * https://github.com/fluent/fluentd/issues/522
* configuration Ruby DSL update (not needed for v0.14.0)

## Upgrading Ruby to 2.1

* Code styles
 * removing rocket hashs ([pull/795](https://github.com/fluent/fluentd/pull/795))
 * keyword arguments
* Travis definitions ([pull/881](https://github.com/fluent/fluentd/pull/881))

## Logging

* add plugin name and id as a header of plugin log lines ([pull/860](https://github.com/fluent/fluentd/pull/860))
  * https://github.com/fluent/fluentd/commit/7a02271e362af9150e272bfac803305dfb94f092

## Tests

* fix test helper to make it easy to get 2 or more unused port ([pull/833](https://github.com/fluent/fluentd/pull/833))
  * https://github.com/fluent/fluentd/commit/1f514600f97c3cd9543f5f29f4e70a1465cd8fae
  * this patch needs more change for default `num=1` for compatibility

## Plugin Miscellaneous

* in_http test fix to check HTTP keepalive is enabled explicitly ([pull/837](https://github.com/fluent/fluentd/pull/837))
  * https://github.com/fluent/fluentd/commit/67f9825853a692d99075e9e67d0a87272f4a19ed
* in_http: character cases of response header ([pull/836](https://github.com/fluent/fluentd/pull/836))
  * https://github.com/fluent/fluentd/pull/562#discussion_r52134343
  * https://github.com/fluent/fluentd/pull/562#discussion_r52134369
* make process global constants obsoleve in `fluent/env` ([pull/854](https://github.com/fluent/fluentd/pull/854))
  * https://github.com/fluent/fluentd/commit/bee2e5ea16dbac6bee139bc76e573ed59e4b2808
  * https://github.com/fluent/fluentd/commit/0d4bde5edb599f5d7cfeaeaae23ffc26c84ca742
* exec_util: check when IOError occurs with message 'stream closed'
  * and apply this patch if needed
  * https://github.com/fluent/fluentd/commit/f69131bb9d24aaa126a3694e9dfb92f7e8dc62fc
* in_dummy: `suspend` option support (not needed for v0.14.0) ([pull/900](https://github.com/fluent/fluentd/pull/900))
  * https://github.com/fluent/fluentd/commit/5be758b6202985f201f39b9a77353b82ddf6a0c9
  * it depends on PluginStorage