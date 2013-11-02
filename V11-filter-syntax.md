# Filter/Copy syntax and nested match

We have several ideas to go. We need feedback! 

## Ideas

* idea 1: `<filter>` syntax and add `filter_*` plugins.
* idea 2: developers use Output plugin to write filtering / converting plugins. Users use nested `<match>` sections for those plugins. But `<source>` can't have nested `<match>` section.
* Idea 3: Similar to 2. but `<source>` can have nested `<match>` sections. But, `<source>` outputs records only to the nested `<match>` sections.

## Example 1

### Idea 1

```
<source>
  type forward
</source>

<filter **>
  type copy

  # real-time aggregation
  <filter>
    type groupcounter
  </filter>
 
  <match>
    type forward
  </match>
</filter>

# archive
<match **>
  type s3
</match>
```

### Idea 2

```
<source>
  type forward
</source>

# real-time aggregation
<copy **>
  type groupcounter
  <match>
    type forward
  </match>
</copy>

# archive
<match **>
  type s3
</match>
```

### Idea 3

```
<source>
  type forward

  # real-time aggregation
  <copy **>
    type groupcounter
    <match>
      type forward
    </match>
  </copy>

  # archive
  <match **>
    type s3
  </match>
</source>
```

## Example 2

### Idea 1

```
<source>
  type forward
  # only forward has copy to groupcounter + forward

  <filter>
    type copy

    <filter>
      type groupcounter
    </filter>
 
    <match>
      type forward
    </match>
  </filter>
</source>

<source>
  type http
  # http goes to s3 directly
</source>

# archive
<match **>
  type s3
</match>
```

### Idea 2

```
<label forward1>
  <source>
    type forward
    # source can't have nested match
  </source>

  <copy **>
    type groupcounter
    <match>
      type forward
    </match>
  </copy>

  <match>
    type redirect
    label archive
  </match>
</label>

<label http1>
  <source>
    type http
  </source>

  <match>
    type redirect
    label archive
  </match>
</label>

<label archive>
  <match **>
    type s3
  </match>
</label>
```

### Idea 3

```
<source>
  type forward
  # source can't have nested match

  <copy **>
    type groupcounter
    <match>
      type forward
    </match>
  </copy>

  <match>
    type redirect
    label archive
  </match>
</source>

<source>
  type http

  <match>
    type redirect
    label archive
  </match>
</source>

<label archive>
  <match **>
    type s3
  </match>
</label>
```