Based on https://github.com/fluent/fluentd/issues/1000

The list below is not sorted with priority. Following items in each sections depends on leading items in many cases (except for Misc).

# Changes proposed for v0.14.x

## Buffer and standard format
* ~~Make it possible to split a large event stream into 2 or more smaller chunks even in bulk append~~ [#1062](https://github.com/fluent/fluentd/pull/1062)
* ~~Create compressed chunk file buffer~~ [#1172](https://github.com/fluent/fluentd/pull/1172)
* Add a field in metadata about record format of buffer chunks
* ~~Create a plugin only for secondary to dump buffer to file~~ [#873](https://github.com/fluent/fluentd/issues/873) [#1154](https://github.com/fluent/fluentd/pull/1154)
* ~~Create a tool to read buffer chunk files with standard format~~ [#1165](https://github.com/fluent/fluentd/pull/1165)

## Forward plugin & protocol
* ~~Add `size` to tell the number of events in a message~~ [#1135](https://github.com/fluent/fluentd/issues/1135)
* ~~Add `chunk_id` to propagate an unique id in a whole cluster for tracing/auditing~~ (it is actually impossible because a event stream (chunk) might be split into 2 or more chunks)
* ~~Merge authentication/authorization handshake protocol~~ [#813](https://github.com/fluent/fluentd/pull/813) [#1136](https://github.com/fluent/fluentd/pull/1136)
* Create Socket/Server plugin helper for TLS
* ~~Make it possible to handle compressed chunks~~ [#504](https://github.com/fluent/fluentd/issues/504) [#1179](https://github.com/fluent/fluentd/pull/1179)

## Multi processes & CPU cores
* Create Socket/Server plugin helper for TCP/UDP
* Make root path for buffers and storages
* Enable multi process mode
* Create Counter API [#858](https://github.com/fluent/fluentd/issues/858) [#855](https://github.com/fluent/fluentd/issues/855) [#1241](https://github.com/fluent/fluentd/pull/1241)
* Make it possible to limit buffer bytesize in system wide
* Change restarting workers to do rolling restart

## Performance optimization
* ~~Add a method to return `time` and `record` on filter plugins (instead of `#format`, with pipeline)~~ [#1140](https://github.com/fluent/fluentd/pull/1140)
* ~~Optimize filters by pipelining `#format` (and another)~~ [#1145](https://github.com/fluent/fluentd/pull/1145)
* Optimize metadata generation in output
* Optimize extracting placeholders in output

## Improve tests
* Add helper feature for checking `#try_write` and `#commit_write`

## Misc development tasks
* ~~Create a plugin helper to create parser/formatter~~ [#1023](https://github.com/fluent/fluentd/pull/1023)
* ~~Add warnings or limitation for too many buffer chunk_keys to avoid combination explosion~~ [#1054](https://github.com/fluent/fluentd/pull/1054)
* ~~Move RecordFilter mixin to lib/fluent/compat~~ [#1044](https://github.com/fluent/fluentd/pull/1044) [#1052](https://github.com/fluent/fluentd/pull/1052)
* ~~Create a plugin helper to inject tag/time into records~~ [#1063](https://github.com/fluent/fluentd/pull/1063)
* ~~Create a plugin helper to inject hostname into records~~ [#804](https://github.com/fluent/fluentd/issues/804) [#1063](https://github.com/fluent/fluentd/pull/1063)
* Create a plugin helper to handle nested records and add a standard syntax for nested keys (JSONPath?) [#902](https://github.com/fluent/fluentd/issues/902) [#649](https://github.com/fluent/fluentd/issues/649)
* ~~Add methods for parser/formatter to CompatParameters plugin helper~~ [#1079](https://github.com/fluent/fluentd/pull/1079)
* Create a built-in plugin generator and template
* ~~Make serverengine log setting configurable (log rotation, etc)~~ [#1235](https://github.com/fluent/fluentd/pull/1235)
* Make it configurable what output plugins do for expiration of retries [#898](https://github.com/fluent/fluentd/issues/898)
* ~~Move `fluent/plugin/*_util.rb` to `fluent/util` with compat module~~ [#1091](https://github.com/fluent/fluentd/pull/1091)
* Make built-in plugins free from ExecUtil to depend on Parser/Formatter plugins [#1297](https://github.com/fluent/fluentd/pull/1297)

## Release management
* Create an automated tests & benchmark for Fluentd core
* Create an automated tests for well known plugins
* Create an automated tests for td-agent
* Create an automated/parallel build process for td-agent

# Changes proposed for v2

* Lazy deserialization hack on event streams and msgpack
  https://gist.github.com/frsyuki/956850ba7696810904225305c42e9379
* `<copy>` section