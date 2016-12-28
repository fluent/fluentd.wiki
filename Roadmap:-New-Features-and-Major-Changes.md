# Roadmap

Only major changes are listed with versions. Planned all features are listed below.

### 2017 Q1
* v0.14.12 (Jan 2017)
  * Multi worker (CPU core) support
* v0.14.x (or v1.x)
  * The new Counter API
  * TLS transferring support
* v1
  * Just marked as v1 without any changes
* v1.x
  * Plugin generator and template
  * Plugin helper for nested records

# New features and changes to be added

## v0.14.x
Some minor features/changes may be implemented in v1.x.

### Buffer and standard format
* Add a field in metadata about record format of buffer chunks

### Forward plugin & protocol
* Create Socket/Server plugin helper for TLS

### Multi processes & CPU cores
* Enable multi process mode [#1386](https://github.com/fluent/fluentd/pull/1386)
* Change restarting workers to do rolling restart
* Specified worker configuration [#1392](https://github.com/fluent/fluentd/issues/1392)
* Create Counter API [#858](https://github.com/fluent/fluentd/issues/858) [#855](https://github.com/fluent/fluentd/issues/855) [#1241](https://github.com/fluent/fluentd/pull/1241)
* Make it possible to limit buffer bytesize in system wide

### Performance optimization
* Optimize metadata generation in output
* Optimize extracting placeholders in output

### Misc development tasks
* Create a plugin helper to handle nested records and add a standard syntax for nested keys (JSONPath?) [#902](https://github.com/fluent/fluentd/issues/902) [#649](https://github.com/fluent/fluentd/issues/649)
* Create a built-in plugin generator and template [#1376](https://github.com/fluent/fluentd/issues/1376)
* Make it configurable what output plugins do for expiration of retries [#898](https://github.com/fluent/fluentd/issues/898)

### Release management
* Create an automated tests & benchmark for Fluentd core
* Create an automated tests for well known plugins
* Create an automated tests for td-agent
* Create an automated/parallel build process for td-agent

## v1.0
(Fluentd v1 SHOULD have NO new features.)

* Drop support for v0 configuration syntax

## v2.0

* Lazy deserialization hack on event streams and msgpack
  https://gist.github.com/frsyuki/956850ba7696810904225305c42e9379
* `<copy>` section
* Buffered input plugins [#1293] (https://github.com/fluent/fluentd/issues/1293)