---
id: manifest-tag-cache
title: Manifest Tag Cache
slug: /advanced-guides/manifest-tag-cache/
---

The manifest tag cache resolves the image tags in the P2P cluster. containerd resolves a tag with
`HEAD /v2/<name>/manifests/<tag>`, and the proxy of the client responds with the manifest that the
tag was resolved to in the cluster, so the images can be pulled by tag when the registry is
unavailable. It requires the scheduler v2.5.5 and the client v1.5.15 or later.

## How it works {#how-it-works}

1. The client gets the manifest of the tag from the scheduler. If it is found, the client responds
   with its digest, media type and size without accessing the registry.
2. Otherwise, the client proxies the request to the registry, and announces the manifest that the
   tag is resolved to to the scheduler.
3. The scheduler keeps the manifest in its cache until the TTL expires.

A tag updated in the registry is seen in the cluster after the TTL expires. Use the digest for the
images that need to follow the updates.

## Configuration {#configuration}

Enable it in `dfdaemon.yaml` of the client and the seed client, refer to
[dfdaemon config](../reference/configuration/client/dfdaemon.md):

```yaml
proxy:
  manifestTagCache:
    enable: true
```

Configure the cache in `scheduler.yaml`, refer to
[scheduler config](../reference/configuration/scheduler.md). Configure Redis for the scheduler,
otherwise the cache is only in the memory and is lost when the scheduler restarts.

```yaml
cache:
  redis:
    ttl: 720h
  local:
    size: 100000
    ttl: 168h
```

For the Helm Charts:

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
