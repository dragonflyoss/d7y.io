---
id: manifest-tag-cache
title: Manifest Tag Cache
slug: /advanced-guides/manifest-tag-cache/
---

This document describes how to configure the manifest tag cache for Dragonfly, it allows the images
to be pulled by tag when the registry is unavailable. containerd resolves a tag with the
`HEAD /v2/<name>/manifests/<tag>` request, and the proxy of the client responds with the image
manifest that the tag was resolved to in the P2P cluster, without accessing the registry.

It requires the scheduler `v2.5.5` and the client `v1.5.15` or later.

## How it works {#how-it-works}

When the proxy receives the `HEAD` request for the manifest referenced by a tag:

1. The client gets the image manifest of the tag from the scheduler. If it is found, the client
   responds with its digest, media type and size, and does not access the registry.
2. Otherwise, the client proxies the request to the registry, and announces the image manifest that
   the tag is resolved to to the scheduler.
3. The scheduler keeps the image manifest in its cache until the TTL expires. The cache is shared by
   the peers in the same scheduler cluster.

Then the image manifest and the layers are pulled by digest, and they are downloaded from the P2P
cluster by the default proxy rules `manifests/sha256.*` and `blobs/sha256.*`. So an image can be
pulled when the registry is unavailable only if it has been pulled in the cluster before, and its
tasks are still cached by the peers.

## Tag updates {#tag-updates}

The client responds with the cached image manifest even if the registry is available, so a tag
updated in the registry is seen in the cluster only after the TTL expires. The TTL is
`cache.redis.ttl` (default `720h`) if Redis is configured for the scheduler, otherwise it is
`cache.local.ttl` (default `168h`). Lower the TTL, or pull by digest for the images that need to
follow the updates, e.g. the `latest` tag.

## Configuration {#configuration}

### Client {#client}

Configure `dfdaemon.yaml` of the client and the seed client, the default path is
`/etc/dragonfly/dfdaemon.yaml`, refer to [dfdaemon config](../reference/configuration/client/dfdaemon.md).

```yaml
proxy:
  manifestTagCache:
    # enable indicates whether to enable the manifest tag cache.
    enable: true
```

### Scheduler {#scheduler}

Configure `scheduler.yaml`, the default path is `/etc/dragonfly/scheduler.yaml`, refer to
[scheduler config](../reference/configuration/scheduler.md). Configure Redis in `database.redis`,
otherwise the cache is only in the memory of each scheduler, and is lost when the scheduler restarts.

```yaml
cache:
  redis:
    # ttl is the time to live of the image manifest in Redis.
    ttl: 720h
  local:
    # size is the size of the LFU cache in the memory, a record takes about 500 bytes.
    size: 100000
    # ttl is the time to live of the image manifest in the memory.
    ttl: 168h
```

### Helm Charts {#helm-charts}

For the helm charts, configure `values.yaml`:

```yaml
redis:
  enable: true

scheduler:
  config:
    cache:
      redis:
        ttl: 720h

client:
  config:
    proxy:
      manifestTagCache:
        enable: true

seedClient:
  config:
    proxy:
      manifestTagCache:
        enable: true
```

## Verify {#verify}

Pull an image by tag on a node, make the registry unavailable, then pull it by tag on another node.
The log of the client shows that the tag is resolved by the scheduler:

```shell
grep "respond with the manifest tag from scheduler" /var/log/dragonfly/dfdaemon/*
```
