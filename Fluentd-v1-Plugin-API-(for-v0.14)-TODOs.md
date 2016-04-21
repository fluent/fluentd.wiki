This is the list about what should be done before v0.14.0 release.

## Plugin API

 * move plugin dictionary to registry ([pull/838](https://github.com/fluent/fluentd/pull/838))
 * separate PluginId from config.rb ([pull/832](https://github.com/fluent/fluentd/pull/832))
 * add Fluent::Plugin::Base ([pull/843](https://github.com/fluent/fluentd/pull/843))
 * add Fluent::Plugin::Input, Fluentd::Plugin::Buffer, Fluent::Plugin::Output, Fluent::Plugin::Filter ([pull/866](https://github.com/fluent/fluentd/pull/866)), ([pull/905](https://github.com/fluent/fluentd/pull/905))
 * move Parser/Formatter/* to Fluent::Plugin and add compatibility layers (`lib/fluent/plugin`) ([pull/906](https://github.com/fluent/fluentd/pull/906))
 * make Fluent::Input,Output,Buffer,Filter as compatibility layer for Fluent::Plugin::*
 * check compatibility for tests
 * add new test driver on Flunet::Test::Driver::*
 * add plugin template and plugin generator command (not needed for v0.14.0)

## Plugin Storage

 * add base class and define API (on Fluent::Plugin::Storage) ([pull/864](https://github.com/fluent/fluentd/pull/864))
 * add configuration params on system config (depends on PluginHelper API)

## Plugin Helper API

It was called as **PluginSupport** API, but PluginHelper looks better now. (`lib/fluent/plugin_helper`)

Must have 1st bunch: ([pull/843](https://github.com/fluent/fluentd/pull/843))
 * EventEmitter
 * Timer
 * Thread
 * EventLoop
 * ChildProcess

Must have plugin storage: ([pull/864](https://github.com/fluent/fluentd/pull/864))
 * Storage (make it possible to handle 2 or more storages if needed)

Must have 2nd bunch (it depends on ServerEngine integration):
 * Socket
 * TCPServer
 * UDPServer

Nice to have for v0.14.0
 * SSLServer (ok after v0.14.0)

## Plugin Re-implementation

 * in/out forward plugin (including merge of secure-forward authorization/authentication features)
 * exec_filter plugin
 * supporting SSL/TLS transporting by in/out forward (ok after v0.14.0)
 * other built-in plugins (ok after v0.14.0)
 * rewrite tests w/ new test drivers, w/o troublesome sleeps