# Workbench on Google Cloud Platform

This tutorial requires base experience with Google Cloud Platform. 
You need to have Google Cloud Project.

## Virtual machine with Workbench

1. [Install docker](https://docs.docker.com/install/linux/docker-ce/debian/)

```sh
$> curl -fsSL get.docker.com | sh
$> groupadd docker
```

2. [Install docker-compose](https://docs.docker.com/compose/install/#install-compose)

```sh
$> curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

3. [Install rbenv]()

```sh
cd ~
git clone git://github.com/sstephenson/rbenv.git .rbenv
git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

source ~/.bash_profile

rbenv install -v 2.5.1
rbenv global 2.5.1

echo "gem: --no-document" > ~/.gemrc

gem install bundler
rbenv rehash
```

4. Create workbench user

```sh
$> useradd --create-home -g users -G docker --shell /bin/bash workbench
$> su workbench
```

4. Download workbench

```sh
$> git clone --recursive https://www.github.com/rubykube/workbench.git && cd workbench
```

5. Download submodules

```sh
$> make update
```

Build docker images

```
$> make build
```

