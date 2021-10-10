# Heroku

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/KiraLT/torrent-stream-server)

> _Heroku forbids P2P services, so your account can be suspended ([learn more](https://github.com/KiraLT/torrent-stream-server/issues/32))_

Deploy to Heroku with one click, works with free tier!

# Okteto

[![Develop on Okteto](https://okteto.com/develop-okteto.svg)](https://cloud.okteto.com/deploy?repository=https://github.com/KiraLT/torrent-stream-server&branch=master)

> _Okteto forbids P2P services, so your account can be suspended ([learn more](https://okteto.com/legal/))._

Deploy to [Okteto](https://okteto.com) with one click, works with free tier!

# NPM package

[![npm version](https://badge.fury.io/js/torrent-stream-server.svg)](https://www.npmjs.com/package/torrent-stream-server)
[![npm downloads](https://img.shields.io/npm/dt/torrent-stream-server)](https://www.npmjs.com/package/torrent-stream-server)

The npm module can be installed with npm or yarn on a local machine, depending on your preference.

```shell
npm install -g torrent-stream-server
```

Once installed, you can always run `torrent-stream-server --help` to see a list of available commands.

## Run server

```shell
torrent-stream-server serve
```
Go to http://127.0.0.1:3000

## Configuration

You can pass [configuration file](./configuration) with `-c` argument:

```shell
torrent-stream-server serve -c config.json
```

# NPX

You can run using [NPX](https://www.npmjs.com/package/npx):

```shell
npx torrent-stream-server serve
```

# From source

[![CodeQL](https://github.com/KiraLT/torrent-stream-server/workflows/CodeQL/badge.svg?branch=master)](https://github.com/KiraLT/torrent-stream-server)
[![code style: prettier](https://img.shields.io/badge/code_style-prettier-ff69b4.svg)](https://github.com/prettier/prettier)

```shell
git clone https://github.com/KiraLT/torrent-stream-server.git
cd torrent-stream-server
npm install
npm run build
npm run start
```

Go to http://127.0.0.1:3000

> Check [Contribution](https://github.com/KiraLT/torrent-stream-server/blob/master/CONTRIBUTING.md) guide for details on how to work with the source.

# Docker

[![Docker](https://github.com/KiraLT/torrent-stream-server/workflows/Docker/badge.svg?branch=master)](https://github.com/users/KiraLT/packages/container/package/torrent-stream-server)

This will start a new instance with the latest version listening on `3000` port (see [all versions](https://github.com/users/KiraLT/packages/container/torrent-stream-server/versions)). 

```shell
docker run -d --name torrent-stream-server ghcr.io/kiralt/torrent-stream-server:latest
```

## Custom port

If you'd like to be able to access the instance from the host without the container's IP, standard port mappings can be used:

```shell
docker run -d --name torrent-stream-server -p 80:3000 ghcr.io/kiralt/torrent-stream-server:latest
```

You'll be able to access it on http://localhost

# Kubernetes

_Deploy with Helm3_


```shell
# Add repository (add only once)
helm3 repo add torrent-stream-server https://kiralt.github.io/torrent-stream-server
helm3 repo update

# Install or update
helm3 upgrade --install torrent-stream-server torrent-stream-server/torrent-stream-server
```

## Configuration

You can change the configuration by providing [values.yaml](https://github.com/KiraLT/torrent-stream-server/blob/master/chart/values.yaml).

## Examples

### Add custom domain

```shell
helm3 upgrade --set ingress.host=domain.com --install torrent-stream-server torrent-stream-server/torrent-stream-server
```

### Set ENV variables

```shell
helm3 upgrade --set env.API_KEY="my key" --install torrent-stream-server torrent-stream-server/torrent-stream-server
```

# VPS

The cheapest way to host something is using VPS (Virtual private server). Check [The safest countries to download torrents](https://www.downloadprivacy.com/safest-countries-to-download-torrents).

## Providers

A list of some cheap VPS providers:

* [OVH](https://www.ovhcloud.com/en/vps/)
* [Hostinger](https://www.hostinger.com/vps-hosting)
* [Dedikuoti](https://www.dedikuoti.lt/#con)

## Setup

1. When buying VPS choose the latest Ubuntu OS
2. Connect to the server via SSH (use [PuTTY](https://www.putty.org/) on Windows).
3. Fetch latest packages info: `sudo apt update`
4. Update all packages: `sudo apt upgrade`
5. Add NodeJS package: `curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -`
6. Install NodeJS: `sudo apt-get install -y nodejs`
7. Install [PM2](https://www.npmjs.com/package/pm2) process manager: `sudo npm install pm2 -g`
8. Install Torrent Stream Server: `sudo npm install torrent-stream-server -g`
9. Start Torrent Stream Server on port 80 with process manager: `sudo PORT=80 pm2 --update-env start torrent-stream-server -- serve`

> Go to http://127.0.0.1 (replace `127.0.0.1` with your server IP). If you get an unsafe warning - check how to [bypass it on chrome](https://www.technipages.com/google-chrome-bypass-your-connection-is-not-private-message).

## SSL & custom domain

The easiest way to connect a custom domain and SSL is using [Cloudflare DNS](https://www.cloudflare.com/dns/). Forward your custom DNS to Cloudflare, then add an `A` record with your server's IP address. Cloudflare will automatically proxy all requests with that domain and a free SSL certificate.

![cloudflare](images/cloudflare.png)