**Recursive clone**

```sh
$> git clone --recursive https://github.com/rubykube/workbench.git
```

**Move to workbench**

```sh
$> cd workbench
```

**Update submodules to latest versions**

```sh
$> make update
```

**Expose ports**

Expose following ports of workbench machine:
- 443
- 80

**Replace domain**

Put `$new_domain` variable equal to your domain and run bash script:

```sh
#!/bin/bash

old_domain="wb.local" 
new_domain="your.domain"

files=(
    "compose/proxy.yaml"
    "compose/backend.yaml"
    "compose/app.yaml"
    "config/trading-ui.env"
    "compose/cryptonodes.yaml"
    "config/integration/fixtures/barong.json"
    "config/integration/fixtures/peatio.json"
    "config/peatio.env"
    "config/barong/seeds.yml"
    "config/toolbox.yaml"
)

for file in files; do
    sed -i "s/${old_domain}/${new_domain}/g" ${file}
done
```

**Build images**

```sh
$> make build
```

**Run the application**

```sh
$> make run
```
