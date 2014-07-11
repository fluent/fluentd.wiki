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