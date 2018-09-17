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

You need to expose `443` and `80` ports of workbench machine

**Replace domain**

Put `new_domain` variable equal to your domain and run bash script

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

Build the images

```sh
$> make build
```

**Optional:** Enable bitcoin

```sh
$> make bitcoin
```

This will create new seeds and start `bitcoind` docker container.

Run the application

```sh
$> make run
```

Now you have peatio up and running.
