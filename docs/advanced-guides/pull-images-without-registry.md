---
id: pull-images-without-registry
title: Pull Images Without Registry
slug: /advanced-guides/pull-images-without-registry/
---

This document describes how Dragonfly pulls the images when the registry is unavailable. The proxy of
the client serves the image from the P2P cluster without accessing the registry, so the image can be
pulled only if it has been pulled in the cluster before, and its tasks are still cached by the peers.

- Pull by digest works by default, it requires the client `v1.5.15` or later.
- Pull by tag requires the manifest tag cache, it requires the scheduler `v2.5.5` and the client
  `v1.5.15` or later.

The following diagram illustrates the requests to pull an image by tag or by digest when the registry is unavailable.

![pull](../resource/advanced-guides/pull-images-without-registry/pull.svg)

## Pull by digest {#pull-by-digest}

The proxy forwards the `HEAD` request for the manifest or the blob referenced by a digest to the
registry. If the registry can not be connected or responds with a server error, the client responds
with the task metadata from the local storage or the peers. Then the manifest and the layers are
downloaded from the P2P cluster by the default proxy rules `manifests/sha256.*` and `blobs/sha256.*`,
refer to [dfdaemon config](../reference/configuration/client/dfdaemon.md).

## Pull by tag {#pull-by-tag}

containerd resolves a tag with the `HEAD /v2/<name>/manifests/<tag>` request, and it is answered by the
registry by default. Enable the manifest tag cache, the proxy responds with the image manifest that
the tag was resolved to in the P2P cluster, then the image is pulled by digest as above.

### How it works {#how-it-works}

When the proxy receives the `HEAD` request for the manifest referenced by a tag:

1. The client gets the image manifest of the tag from the scheduler. If it is found, the client
   responds with its digest, media type and size, and does not access the registry.
2. Otherwise, the client proxies the request to the registry, and announces the image manifest that
   the tag is resolved to to the scheduler.
3. The scheduler keeps the image manifest in its cache until the TTL expires. The cache is shared by
   the peers in the same scheduler cluster.

### Tag updates {#tag-updates}

The client responds with the cached image manifest even if the registry is available, so a tag
updated in the registry is seen in the cluster only after the TTL expires. The TTL is
`cache.redis.ttl` (default `720h`) if Redis is configured for the scheduler, otherwise it is
`cache.local.ttl` (default `168h`). Lower the TTL, or pull by digest for the images that need to
follow the updates, e.g. the `latest` tag.

### Configure the client {#configure-the-client}

Configure `dfdaemon.yaml` of the client and the seed client, the default path is
`/etc/dragonfly/dfdaemon.yaml`, refer to [dfdaemon config](../reference/configuration/client/dfdaemon.md).

```yaml
proxy:
  manifestTagCache:
    # enable indicates whether to enable the manifest tag cache.
    enable: true
```

### Configure the scheduler {#configure-the-scheduler}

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

### Configure the helm charts {#configure-the-helm-charts}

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

### Verify {#verify}

Pull an image by tag on a node, make the registry unavailable, then pull it by tag on another node.
The log of the client shows that the tag is resolved by the scheduler:

```shell
grep "respond with the manifest tag from scheduler" /var/log/dragonfly/dfdaemon/*
```
