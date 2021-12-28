AssettoServer will refuse to start with some common misconfigurations. You can choose to ignore these errors by setting the corresponding value in `extra_cfg.yml`.

## Missing car checksums
This error will be shown when `data.acd` cannot be found for one or more cars. A checksum for `data.acd` is required to prevent people from cheating by modifying their car data. If you want to allow players to modify their car data you have to ignore this warning by setting this in `extra_cfg.yml`:
```yaml
IgnoreConfigurationErrors:
  MissingCarChecksums: true
```
