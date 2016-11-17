The list below is not sorted with priority. Following items in each sections depends on leading items in many cases (except for Misc).

# Changes proposed for v0.14.x

## Buffer and standard format
* Add a field in metadata about record format of buffer chunks

## Forward plugin & protocol
* Create Socket/Server plugin helper for TLS

## Multi processes & CPU cores
* Create Socket/Server plugin helper for TCP/UDP [#1312] (https://github.com/fluent/fluentd/pull/1312)
* Make root path for buffers and storages
* Enable multi process mode
* Create Counter API [#858](https://github.com/fluent/fluentd/issues/858) [#855](https://github.com/fluent/fluentd/issues/855) [#1241](https://github.com/fluent/fluentd/pull/1241)
* Make it possible to limit buffer bytesize in system wide
* Change restarting workers to do rolling restart

## Performance optimization
* Optimize metadata generation in output
* Optimize extracting placeholders in output

## Improve tests
* Add helper feature for checking `#try_write` and `#commit_write`

## Misc development tasks
* Create a plugin helper to handle nested records and add a standard syntax for nested keys (JSONPath?) [#902](https://github.com/fluent/fluentd/issues/902) [#649](https://github.com/fluent/fluentd/issues/649)
* Create a built-in plugin generator and template
* Make it configurable what output plugins do for expiration of retries [#898](https://github.com/fluent/fluentd/issues/898)
* Make built-in plugins free from ExecUtil to depend on Parser/Formatter plugins [#1297](https://github.com/fluent/fluentd/pull/1297)

## Release management
* Create an automated tests & benchmark for Fluentd core
* Create an automated tests for well known plugins
* Create an automated tests for td-agent
* Create an automated/parallel build process for td-agent

# Changes proposed for v1
(Fluentd v1 SHOULD have NO new features.)

# Changes proposed for v2

* Lazy deserialization hack on event streams and msgpack
  https://gist.github.com/frsyuki/956850ba7696810904225305c42e9379
* `<copy>` section
* Buffered input plugins [#1293] (https://github.com/fluent/fluentd/issues/1293)