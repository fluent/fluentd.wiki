# Filter & Label

## syntax

```conf
<source>
  type forward
  @label archive
</source>

<source>
  type http
  ...
  @label mydebug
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
