The list is based on community feedback.

# v0.12

Currently, v0.12 is security maintenance mode since the end of 2019.
 See [Drop schedule announcement in 2019](https://www.fluentd.org/blog/drop-schedule-announcement-in-2019)

# v1

* out_forward: `keepalive` support. Check [keep_forward](https://github.com/sonots/fluent-plugin-keep-forward).
* out_file: Rotation support. Need feedback because we have logrotate or similar tool
* in_http: HTTPS support. Need to migrate to socket helper first.
* in_syslog: HTTPS support. It should be done by socket helper
* in_monitor_agent: Use cool.io instead of webrick if needed
* in_tail: automatic compaction of pos file
* buffer: [chunkio](https://github.com/edsiper/chunkio) based buffer
* config: Environment variable based condition for docker/k8s use case
* Replace cool.io with [async](https://github.com/socketry/async)
* Make test stable
* Drop dead ruby version support

# v2

* Input side buffer for more flexible flow control
* [Ractor(FKA Guild)](https://rubykaigi.org/2018/presentations/ko1.html) based concurrency
* Remove v0.12 code and API
* Use C extension for core to improve the performance
* Make `strict_config_value=true` by default
* Concurrent in_tail
* [v2 issues](https://github.com/fluent/fluentd/issues?q=is%3Aissue+is%3Aopen+label%3Av2)

# Treasure Agent

<s>Support ARM platform for rpm/deb</s> Done (since td-agent 4)

# Docker

<s>Become official image to support more platforms</s> ([link](https://hub.docker.com/_/fluentd/))
