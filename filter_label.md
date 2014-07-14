# Filter & Label

## syntax

### filter

```
<filter [PATTERN]>
  type NAME
  ...
</filter>
```

### filter_set

```
<filter_set @NAME>
  <filter [PATTERN]>
    type TYPE
    ...
  </filter>

  ...
</filter_set>

<filter [PATTERN]>
  type filter_set
  name @NAME
</filter>
```

* (@tagomoris)
 * What `name` attribute means? Forwarding to filter_set? Or other?
 * Is `@NAME` of `filter_set` different from `@NAME` of `label`? Are there any diff?
 * Attribute name `name` is too popular word for reserved attribute name
  * Probably many plugins now use `name` attribute.
  * If `@NAME` means label, `@label` can be available also in `<filter>` sections.
  * (@frsyuki)
    * Concept of filter_set is to declare a sequence of filters sot hat we can reuse it many times.
    * `filter_set` is a special plugin which uses the declared sequence of filters. `filter_set` supports only `name` attribute to specify a declared sequence.
      * so, `name` attribute doesn't conflict with other attributes because `name` is the only parameter
* (@tagomoris)
 * Does `_set` means filters without fixed order?
 * It seems better to use `filter_list` or simply `filters`.
 * (@frsyuki)
   * `filter_list` sounds better name. Or how about `filter_group`?
* (@sonots)
 * Both `filter_set`'s name and `label`'s name start from `@`? It would be open to misunderstanding. 
   * (@sonots) Ah, so it is a declared symbol. Understand. 
* (@sonots)
 * Cannot `filter_set` have `match` section?

### label

```
<source>
  type TYPE
  @label @NAME
</source>

<label @NAME>
  <filter [PATTERN]>
  </filter>

  ...

  <match [PATTERN]>
  <match>
</label>
```

* (@tagomoris)
 * Only `label` section can have `match` sections?
 * (@frsyuki)
   * No. `label` and top-level can have `match` sections (for backward-compatibility reason)
* (@sonots)
 * Can `label` section be only a first-level section? That is, `<match><label>` nesting is not allowed?
* (@sonots)
 * In my understanding, the `label` is used only for routing inside a process. `tag` is used in forwarding messages among multiple processes. Is this correct?
* (@sonots)
 * `@label @LABELANME` is available only for `source` and `copy`?

### copy

```
<source>
  type TYPE
  ...
</source>

<copy [PATTERN]>
  type NAME
</copy>

<match [PATTERN]>
  type TYPE
  ...
</match>
```

### copy + label

```
<source>
  type TYPE
  ...
</source>

<copy [PATTERN]>
  @label NAME
</copy>

<label NAME>
  <filter [PATTERN]>
    type TYPE
    ...
  </filter>

  ...

  <match [PATTERN]>
    type TYPE
    ...
  <match>
</label>
```


## Example

### sharing filter sets

```
<source>
  type forward
  @label @archive
</source>

<source>
  type http
  @label @mydebug
</source>

<filter_set @add_host_info>
  <filter **>
    type xyz1
  </filter>
  <filter **>
    type xyz2
  </filter>
</filter_set>

<label @archive>
  # apply common filters using filter_set
  <filter **>
    type filter_set
    name @add_host_info
  </filter>

  <match **>
    type s3
    ...
  </match>
</label>

<label @mydebug>
  # apply common filters using filter_set
  <filter **>  # note: "**" is optional. this tag can be <filter>
    type filter_set
    name @add_host_info
  </filter>

  <match **>  # note: "**" is optional. this tag can be <match>
    type stdout
  </match>
</label>
```

* (@tagomoris)
 * Must Label names be like `@STRING`?
 * (@frsyuki)
   * Yes, that's the idea here. Concept is that declared symbol names in the config file have `@`

### archive & alerting

```
<source>
  type forward
</source>

<copy>
  @label @alert
</copy>

<match>
  type s3
  ...
</match>

<label @alert>
  <filter>
    type grep
  </filter>

  <match>
    type hipchat
    ...
  </match>
</label>
```