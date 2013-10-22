# Filter/Copy syntax and nested match

We have several ideas to go. We need feedback! 

## Ideas

### Idea 1: `<filter>` syntax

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

### Idea 2: `<copy>` syntax instead of `<filter>`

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
