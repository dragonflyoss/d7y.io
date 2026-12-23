---
id: scheduler
title: Scheduler
slug: /reference/configuration/scheduler/
---

## Configure Scheduler YAML File {#configure-scheduler-yaml-file}

The default path for the scheduler yaml configuration file is `/etc/dragonfly/scheduler.yaml` in linux,
and the default path is `$HOME/.dragonfly/config/scheduler.yaml` in darwin.

```yaml
# Server scheduler instance configuration.
server:
# # Access ip for other services,
# # when local ip is different with access ip, advertiseIP should be set.
# advertiseIP: 127.0.0.1
# # Access port for other services,
# # when local ip is different with access port, advertisePort should be set.
# advertisePort: 8002
# # Listen ip.
# listenIP: 0.0.0.0
#
# Port is the ip and port scheduler server listens on.
  port: 8002
# # GRPC server tls configuration.
# tls:
#   # CA certificate file path for mTLS.
#   caCert: /etc/ssl/certs/ca.crt
#   # Certificate file path for mTLS.
#   cert: /etc/ssl/certs/server.crt
#   # Key file path for mTLS.
#   key: /etc/ssl/private/server.pem
#
  # RequestRateLimit is the maximum number of requests per second for the gRPC server. It limits both the rate of
  # unary gRPC requests and the rate of new stream gRPC connection, default is 4000 req/s.
  requestRateLimit: 4000

  # logLevel specifies the logging level for the scheduler.
  # Default: "info"
  # Supported values: "debug", "info", "warn", "error", "panic", "fatal"
  logLevel: "info"

  # logFormat specifies the format of the console logs for the scheduler, used when console is true.
  # "json" prints one JSON object per line. Log files are always JSON.
  # Default: "console"
  # Supported values: "console", "json"
  logFormat: "console"

  # logMaxSize specifies maximum size in megabytes of log files before rotation for the scheduler.
  # Default: 1024
  logMaxSize: 1024

  # logMaxAge specifies maximum number of days to retain old log files for the scheduler.
  # Default: 7
  logMaxAge: 7

  # logMaxBackups specifies maximum number of old log files to keep for the scheduler.
  # Default: 20
  logMaxBackups: 20

  # logDir is the log directory.
  # In linux, default value is /var/log/dragonfly.
  # In macos(just for testing), default value is /Users/$USER/.dragonfly/logs.
  logDir: ''

  # cacheDir is dynconfig cache directory.
  # In linux, default value is /var/cache/dragonfly.
  # In macos(just for testing), default value is /Users/$USER/.dragonfly/cache.
  cacheDir: ''
  
  # pluginDir is the plugin directory.
  # In linux, default value is /usr/local/dragonfly/plugins.
  # In macos(just for testing), default value is /Users/$USER/.dragonfly/plugins.
  pluginDir: ''

# Scheduler policy configuration.
scheduler:
  # Algorithm configuration for different scheduling algorithms.
  # Currently only supports "default".
  # Also supports custom plugin extensions by setting the algorithm value to "plugin"
  # and placing the compiled `d7y-scheduler-plugin-evaluator.so` file in the
  # dragonfly working directory under the plugins folder.
  algorithm: default
  # backToSourceCount is single task allows the peer to back-to-source count.
  backToSourceCount: 200
  # retryBackToSourceLimit reaches the limit, then the peer back-to-source.
  retryBackToSourceLimit: 3
  # Retry scheduling limit times.
  retryLimit: 5
  # Retry scheduling interval.
  retryInterval: 1s
  # GC metadata configuration.
  gc:
    # pieceDownloadTimeout is the timeout of downloading piece.
    pieceDownloadTimeout: 30m
    # peerGCInterval is the interval of peer gc.
    peerGCInterval: 5m
    # peerTTL is the ttl of peer. If the peer has been downloaded by other peers,
    # then PeerTTL will be reset
    peerTTL: 720h
    # taskGCInterval is the interval of task gc. If all the peers have been reclaimed in the task,
    # then the task will also be reclaimed.
    taskGCInterval: 30m
    # hostGCInterval is the interval of host gc.
    hostGCInterval: 5m
    # hostTTL is time to live of host. If host announces message to scheduler,
    # then HostTTl will be reset.
    hostTTL: 1h

# Database info used for server.
# database:
  # # Redis configuration.
  # redis:
    # # Redis addresses.
    # addrs:
    # - redis-service:6379
    # # Redis sentinel master name.
    # masterName: ''
    # # Redis username.
    # username: ''
    # # Redis password.
    # password: ''
    # # Redis broker DB.
    # brokerDB: 1
    # # Redis backend DB.
    # backendDB: 2
  # # Redis TLS client configuration.
  # tls:
  #   # caCert is the CA certificate file path for Redis TLS handshake.
  #   caCert: /etc/dragonfly/redis/ca.crt
  #   # cert is the client certificate file path for Redis mTLS handshake.
  #   cert: /etc/dragonfly/redis/tls.crt
  #   # key is the client key file path for Redis mTLS handshake.
  #   key: /etc/dragonfly/redis/tls.key
  #   # insecureSkipVerify controls whether the client verifies the server's
  #   # certificate chain and hostname.
  #   insecureSkipVerify: false

# Scheduler cache. It keeps the image manifests that the peers announce, which
# resolve the manifest tags when proxy.manifestTagCache is enabled in dfdaemon.
# The local cache is in front of redis, and it is the only cache if redis is
# not configured.
cache:
  # Redis cache configure.
  redis:
    # Cache ttl configure. A tag resolves to the announced image manifest
    # until its ttl expires, even if the tag is updated in the registry.
    ttl: 720h
  # Local cache configure.
  local:
    # LFU cache size. A record takes about 500 bytes.
    size: 100000
    # Cache ttl configure.
    ttl: 168h

# Dynamic data configuration.
dynConfig:
  # Dynamic config refresh interval.
  refreshInterval: 1m

# Scheduler host configuration.
host:
  # idc is the idc of scheduler instance.
  idc: ''
  # location is the location of scheduler instance.
  location: ''

# Manager configuration. The addr is optional. If the addr is not configured,
# the scheduler runs without the manager: the dynamic configuration is loaded
# from the local dynconfig.yaml file instead of being fetched from the manager,
# and the manager-dependent features (e.g. announcer) are disabled, refer to
# Configure Scheduler Dynconfig YAML File.
# manager:
  # # addr is manager access address.
  # addr: manager-service:65003
  # # schedulerClusterID cluster id to which scheduler instance belongs.
  # schedulerClusterID: 1
  # # keepAlive keep alive configuration.
  # keepAlive:
    # # KeepAlive interval.
    # interval: 5s
# # GRPC client tls configuration.
# tls:
#   # CA certificate file path for mTLS.
#   caCert: /etc/ssl/certs/ca.crt
#   # Certificate file path for mTLS.
#   cert: /etc/ssl/certs/client.crt
#   # Key file path for mTLS.
#   key: /etc/ssl/private/client.pem

# Seed peer configuration.
seedPeer:
  # # GRPC client tls configuration.
  # tls:
  #   # CA certificate file path for mTLS.
  #   caCert: /etc/ssl/certs/ca.crt
  #   # Certificate file path for mTLS.
  #   cert: /etc/ssl/certs/client.crt
  #   # Key file path for mTLS.
  #   key: /etc/ssl/private/client.pem

# Machinery async job configuration,
# see https://github.com/RichardKnop/machinery.
job:
  # Scheduler enable job service.
  enable: true
  # Number of workers in global queue.
  globalWorkerNum: 500
  # Number of workers in scheduler queue.
  schedulerWorkerNum: 500
  # Number of workers in local queue.
  localWorkerNum: 1000

# Enable prometheus metrics.
metrics:
  # Scheduler enable metrics service.
  enable: true
  # Metrics service address.
  addr: ':8000'
  # Enable host metrics.
  enableHost: false

# Network configuration.
network:
  # enableIPv6 indicates whether to enable IPv6 networking.
  enableIPv6: false

# Console shows log on console.
console: true

# Listen port for pprof, default is -1 (meaning disabled).
pprofPort: -1

# tracing is the tracing configuration for dfdaemon.
# tracing:
#   # Protocol specifies the communication protocol for the tracing server.
#   # Supported values: "http", "https", "grpc" (default: None).
#   # This determines how tracing logs are transmitted to the server.
#   protocol: grpc
#   # endpoint is the endpoint to report tracing log, example: "localhost:4317".
#   endpoint: localhost:4317
#   # path is the path to report tracing log, example: "/v1/traces" if the protocol is "http" or "https".
#   path: "/v1/traces"
#   # headers is the grpc's headers to send with tracing log.
#   headers: {}
```

## Configure Scheduler Dynconfig YAML File {#configure-scheduler-dynconfig-yaml-file}

When `manager.addr` is not configured, the scheduler runs without the manager and loads
the dynamic configuration from a local `dynconfig.yaml` file (typically mounted as a
Kubernetes ConfigMap) instead of fetching it from the manager.

The default path for the scheduler dynconfig yaml configuration file is `/etc/dragonfly/dynconfig.yaml`
in linux, and the default path is `$HOME/.dragonfly/config/dynconfig.yaml` in darwin. The path can be
overridden with the `--dynconfig` flag. If the file does not exist, it is generated with the default
values on startup. The configuration is refreshed periodically according to the
`dynConfig.refreshInterval` in `scheduler.yaml`, default is `1m`.

```yaml
# applications is the applications configuration.
applications: []

# seedPeerClusterConfig is the seed peer cluster configuration.
seedPeerClusterConfig:
  # loadLimit is the seed peer concurrent upload limit.
  loadLimit: 2000

# schedulerClusterConfig is the scheduler cluster configuration.
schedulerClusterConfig:
  # candidateParentLimit is the candidate parent limit for scheduling.
  candidateParentLimit: 3
  # filterParentLimit is the filter parent limit for scheduling.
  filterParentLimit: 15

# schedulerClusterClientConfig is the client configuration.
schedulerClusterClientConfig:
  # loadLimit is the peer concurrent upload limit.
  loadLimit: 200
```
