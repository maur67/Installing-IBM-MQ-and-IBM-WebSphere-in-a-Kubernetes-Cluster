# Installing IBM MQ 10.0.0.0 and IBM WebSphere Liberty in a Kubernetes Cluster (ARM64)

**Operational guide for design, multi-stage builds (`linux/arm64`), NetworkPolicy, RBAC, health check probes, and diagnostics on Minikube**

* **Author:** Maurizio Delle Fratte
* **Document Version:** 1.0 - Official Release
* **Date:** November 2026

---

## Table of Contents

1. [Introduction and Solution Architecture](#1-introduction-and-solution-architecture)
   * [A. Architectural Diagram, MQ Parameters, and Network Flows](#a-architectural-diagram-mq-parameters-and-network-flows)
2. [Architectural Principles: NetworkPolicy, RBAC, and Health Probes](#2-architectural-principles-networkpolicy-rbac-and-health-probes)
   * [A. Network Segmentation, RBAC Identity, and Health Probes](#a-network-segmentation-rbac-identity-and-health-probes)
3. [Resource Sizing, ARM64 Download, and Multi-Stage Dockerfiles](#3-resource-sizing-arm64-download-and-multi-stage-dockerfiles)
   * [A. Resource Sizing and IBM MQ ARM64 Archive Download](#a-resource-sizing-and-ibm-mq-arm64-archive-download)
   * [B. LIB-Dockerfile and MQ-Dockerfile (`linux/arm64`)](#b-lib-dockerfile-and-mq-dockerfile-linuxarm64)
4. [Image Builds on Minikube and Modular YAML Manifests](#4-image-builds-on-minikube-and-modular-yaml-manifests)
   * [A. Builds on the Minikube Docker Daemon and Matrix of the 6 YAML Manifests](#a-builds-on-the-minikube-docker-daemon-and-matrix-of-the-6-yaml-manifests)
   * [B. YAML Manifests: Namespace, Storage, ConfigMap/Secret, and NetworkPolicy](#b-yaml-manifests-namespace-storage-configmapsecret-and-networkpolicy)
   * [C. YAML Manifests: RBAC and Workloads (Deployment & Health Probes)](#c-yaml-manifests-rbac-and-workloads-deployment--health-probes)
5. [Deployment Procedure, Post-Deploy Operations, and IVT Testing](#5-deployment-procedure-post-deploy-operations-and-ivt-testing)
   * [A. Dropins Preparation, Applying Manifests, and Updates](#a-dropins-preparation-applying-manifests-and-updates)
   * [B. IVT Functional Verification via Browser and CLI (`curl`)](#b-ivt-functional-verification-via-browser-and-cli-curl)
6. [Diagnostics, Logs, MQ/Liberty Status Verification, and Test Suite](#6-diagnostics-logs-mqliberty-status-verification-and-test-suite)
   * [A. Log Collection, `server.xml` Inspection, and RBAC/NetworkPolicy Verification](#a-log-collection-serverxml-inspection-and-rbacnetworkpolicy-verification)
   * [B. Operational Verification Suite and Real Diagnostic Output](#b-operational-verification-suite-and-real-diagnostic-output)
7. [Software Licenses, Legal Disclaimer, and GitHub Repository Guidelines](#7-software-licenses-legal-disclaimer-and-github-repository-guidelines)
   * [A. Third-Party Software & Component Licenses](#a-third-party-software--component-licenses)
   * [B. Legal Disclaimer ("AS IS" & Non-Production Warning)](#b-legal-disclaimer-as-is--non-production-warning)
   * [C. GitHub Repository Publishing Requirements & Open-Source License](#c-github-repository-publishing-requirements--open-source-license)

---

## Description

This document defines the reference architecture and end-to-end operational procedures for containerized provisioning of **IBM MQ 10.0.0.0** (Non-Install ARM64) and **IBM WebSphere Liberty** (Java 17 OpenJ9 on `ubi-minimal`) on Kubernetes clusters (Minikube) using the `linux/arm64` architecture. The configuration is modularized across six YAML manifests (`namespace-services.yaml`, `storage.yaml`, `config-secrets.yaml`, `network-policies.yaml`, `rbac.yaml`, and `workloads.yaml`) in the `middleware-test` namespace, including NetworkPolicy segmentation, RBAC identity, health probes (`startupProbe`, `readinessProbe`, `livenessProbe`), and diagnostic verification playbooks.

### Official Technology References
* **IBM MQ 10.0.0.0 Documentation:** https://www.ibm.com/docs/en/ibm-mq/10.0
* **IBM WebSphere Liberty Documentation:** https://www.ibm.com/docs/en/was-liberty/base
* **Kubernetes Network Policies & RBAC Reference:** https://kubernetes.io/docs/concepts/services-networking/network-policies/
* **Minikube Documentation (Docker Driver & Mounts):** https://minikube.sigs.k8s.io/docs/

---

## 1. Introduction and Solution Architecture

The solution implements a containerized enterprise middleware stack on the `linux/arm64` (`aarch64`) architecture, combining IBM WebSphere Liberty as the Jakarta EE 10 application runtime and IBM MQ 10.0.0.0 (Non-Install ARM64 distribution) as the message broker. The target environment is designed for edge/lab nodes on a Raspberry Pi 5 (8 GB RAM) running Minikube with the Docker driver, while maintaining full replicability for enterprise cloud-native environments.

Each operational responsibility is separated into distinct declarative artifacts: multi-stage images on the local registry/Minikube daemon, runtime configurations in ConfigMaps and Secrets, persistent storage via a PersistentVolume (`hostPath` mounted at `/mnt/raspberry-dropins`), traffic rules in NetworkPolicies, permissions in RBAC, and lifecycle checks via Kubernetes probes.

### A. MQ Parameters

In the `middleware-test` namespace, the JMS/JCA client running on the `liberty-mq-ivt` Pod uses the `wmq.jakarta.jmsra.rar` Resource Adapter and the `wmq.jakarta.jmsra.ivt.ear` test application mounted at `/config/dropins`. Application traffic to the broker traverses the ClusterIP Service `ibm-mq-svc` on port `1414/TCP` to the `ibm-mq` Pod.

| MQ Parameter | Configured Value | Role in the Architecture |
| :--- | :--- | :--- |
| **Queue Manager** | `QM_TEST_PI5` | Queue Manager created and started in the `ibm-mq` Pod (`MQ_QMGR`). |
| **Host / Endpoint** | `ibm-mq-svc` | Internal DNS name of the ClusterIP Service in the `middleware-test` namespace. |
| **TCP Port** | `1414` | Port of the `LISTENER.TCP` listener exposed by `ibm-mq-svc` (`MQ_PORT="1414"`). |
| **MQ Listener** | `LISTENER.TCP` | TCP listener verified by the `readinessProbe` via `chkmqready`. |
| **SVRCONN Channel** | `DEV.APP.SVRCONN` | Server-connection (`CLIENT`) channel for JMS connections from Liberty. |
| **Application Queue** | `DEV.QUEUE.1` | Local queue bound to `IVTQueue` and `jmsActivationSpec` with OAM permissions. |

---

## 2. Architectural Principles: NetworkPolicy, RBAC, and Health Probes

### A. Network Segmentation, RBAC Identity, and Health Probes

The architecture applies the principle of least privilege at the network, service identity, and container security levels, while ensuring health probes align with OpenJ9 JVM and IBM MQ Queue Manager startup times.

* **NetworkPolicy (Default-Deny and Explicit Flow):** `netpol-default-deny-middleware-test` applies deny on Ingress and Egress for all Pods in `middleware-test`. `netpol-liberty-mq-ivt` enables ingress on `9080/TCP` and `9443/TCP`, egress on `1414/TCP` to `app: ibm-mq`, and DNS egress (`53/UDP` and `53/TCP`) to `kube-dns` in `kube-system`; `netpol-ibm-mq` enables ingress on `1414/TCP` only from `app: liberty-mq-ivt` and DNS egress.
* **Container Identity and RBAC:** `ibm-mq` runs with UID/GID `1000` (`mqm`) and `fsGroup: 1000`, whereas `liberty-mq-ivt` uses `fsGroup: 0` (UID `1001` in the image). The `middleware-workload-sa` ServiceAccount is bound to the `middleware-workload-role` Role (resource management in the `middleware-test` namespace) and the `middleware-cluster-reader-role` ClusterRole (read-only access to `nodes`, `persistentvolumes`, `namespaces`, and `storageclasses`).
* **IBM MQ Probes (`/opt/mqm-scripts`):** `startupProbe` runs `chkmqstarted` (`dspmq` for `RUNNING` or `RUNNING AS STANDBY`), `readinessProbe` runs `chkmqready` (verifies QMGR `RUNNING` and LSSTATUS `RUNNING` via `runmqsc`), and `livenessProbe` runs `chkmqhealthy` (`PING QMGR` with a 3-second timeout).
* **Liberty Probes (`mpHealth-4.0`):** the `liberty-mq-ivt` Deployment exposes the `/health/started`, `/health/ready`, and `/health/live` endpoints on port `9080` through the `mpHealth-4.0` feature configured in `server.xml`.
* **JNDI Uniqueness:** the `IVTCF`, `IVTQueue`, and `jmsActivationSpec` (`wmq.jakarta.jmsra.ivt/WMQ_JAKARTA_IVT_MDB/WMQ_JAKARTA_IVT_MDB`) references are centralized in `liberty-server-xml` with dynamic resolution of `${env.*}` environment variables.

---

## 3. Resource Sizing, ARM64 Download, and Multi-Stage Dockerfiles

### A. Resource Sizing and IBM MQ ARM64 Archive Download

CPU and memory `requests` and `limits` are tuned to keep the overall footprint within ~4.0–4.5 GB of RAM on a Raspberry Pi 5 node with 8 GB physical memory, leaving headroom for the host operating system and the Docker daemon.

| Component / Workload | Allocation & Technical Parameters (Minikube ARM64) |
| :--- | :--- |
| **Liberty Pod (`liberty-mq-ivt`)** | OpenJ9 Heap: `-Xms128m -Xmx512m` \| Shared classes: `-Xscmx64m` \| Req: `384Mi` RAM / `250m` CPU \| Lim: `768Mi` RAM / `2000m` CPU \| HTTP Probes: `/health/started`, `/health/ready`, `/health/live` (`9080`). |
| **IBM MQ Pod (`ibm-mq`)** | Req: `512Mi` RAM / `250m` CPU \| Lim: `1536Mi` RAM / `1500m` CPU \| TCP Port: `1414` \| Exec Probes (`/opt/mqm-scripts`): `chkmqstarted`, `chkmqready`, `chkmqhealthy`. |
| **Minikube Node** | `minikube start --driver=docker --cpus=3 --memory=4096m --mount --mount-string="$HOME/liberty-mq-ivt/dropins-host:/mnt/raspberry-dropins"` |
| **Overall Footprint** | Estimated cluster RAM: ~4.0–4.5 GB out of 8 GB \| Image and volume space: ~2.8–3.8 GB. |

Before starting the Docker builds, download the IBM MQ 10.0.0.0 archive for Linux ARM64 into the `~/liberty-mq-ivt` directory and extract `wmq.jakarta.jmsra.ivt.ear`.

**1. Change to the working directory and download the IBM MQ 10.0.0.0 ARM64 archive**
```bash
cd ~/liberty-mq-ivt
curl -LO https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/messaging/mqadv/10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz --connect-timeout 3600 --retry-delay 1 --keepalive-time 1
```
**2. Verify the paths of the .rar and .ivt.ear files in the archive**
```bash
tar -tzf 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz | grep -E "wmq\.jakarta\.jmsra\.(rar|ivt\.ear)" || true
```
**3. Extract wmq.jakarta.jmsra.ivt.ear into the current directory**
```bash
tar -zxvf ~/liberty-mq-ivt/10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz --strip-components=3 java/lib/jca/wmq.jakarta.jmsra.ivt.ear
```

### B. LIB-Dockerfile and MQ-Dockerfile (`linux/arm64`)

`LIB-Dockerfile` extracts `wmq.jakarta.jmsra.rar` in an intermediate `builder` stage, installs Liberty features via `features.sh`, assigns ownership to UID `1001`, and finalizes the server with `configure.sh`.
`MQ-Dockerfile` installs the Non-Install binaries into `/opt/mqm` on `ubi-minimal`, creates the `mqm` user (`1000:1000`), runs `crtmqdir -a -f`, and accepts the license non-interactively.

#### `LIB-Dockerfile` — IBM WebSphere Liberty ARM64 Multi-Stage Build

```dockerfile
# syntax=docker/dockerfile:1.6
# 1. Builder stage: extracting the Jakarta Messaging Resource Adapter
FROM icr.io/appcafe/websphere-liberty:full-java17-openj9-ubi-minimal AS builder
USER root
RUN microdnf install -y --nodocs tar gzip findutils && mkdir -p /tmp/mq-dl /tmp/wmq-stage
COPY 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz /tmp/mq-dl/
RUN cd /tmp/mq-dl && tar -xzf 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz && RAR_SRC=$(find /tmp/mq-dl -name "wmq.jakarta.jmsra.rar" -type f | head -n 1) && test -n "$RAR_SRC" -a -s "$RAR_SRC" && cp "$RAR_SRC" /tmp/wmq-stage/wmq.jakarta.jmsra.rar && rm -rf /tmp/mq-dl && microdnf clean all && rm -rf /var/cache/dnf /var/cache/yum /tmp/dnf*

# 2. Runtime stage: feature configuration, RAR, and /config/dropins directory
FROM icr.io/appcafe/websphere-liberty:full-java17-openj9-ubi-minimal AS runtime
USER root
RUN mkdir -p /opt/ibm/wmq /config/dropins /config-override && chown -R 1001:0 /opt/ibm/wmq /config /config-override
RUN features.sh
COPY --from=builder --chown=1001:0 /tmp/wmq-stage/wmq.jakarta.jmsra.rar /opt/ibm/wmq/wmq.jakarta.jmsra.rar
RUN configure.sh && rm -rf /output/workarea /tmp/*
USER 1001
CMD ["/opt/ibm/wlp/bin/server", "run", "defaultServer"]
EXPOSE 9080 9443
```

#### `MQ-Dockerfile` — IBM MQ 10.0.0.0 Non-Install ARM64 Image (UBI 9)

```dockerfile
# syntax=docker/dockerfile:1.6
# 1. UBI 9 minimal base, mqm user (UID/GID 1000), and utility packages
FROM registry.access.redhat.com/ubi9/ubi-minimal AS mq-arm64
USER root
RUN microdnf install -y --nodocs tar gzip findutils bash procps shadow-utils which     && groupadd --system --gid 1000 mqm     && useradd --system --uid 1000 --gid mqm --home-dir /var/mqm mqm     && mkdir -p /opt/mqm /opt/mqm/bin/healthcheck /var/mqm /tmp/mq-download /tmp/mq-unpack
COPY 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz /tmp/mq-download/

# 2. Extract binaries to /opt/mqm, crtmqdir, license acceptance, and permissions
RUN tar -xzf /tmp/mq-download/10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz -C /tmp/mq-unpack && CRT_BIN=$(find /tmp/mq-unpack -path "*/bin/crtmqdir" -type f | head -n 1) && test -n "$CRT_BIN" -a -x "$CRT_BIN" && MQ_SRC_DIR=$(dirname "$(dirname "$CRT_BIN")") && cp -a "$MQ_SRC_DIR"/. /opt/mqm/ && rm -rf /tmp/mq-download /tmp/mq-unpack && test -x /opt/mqm/bin/crtmqdir && if [ -x /opt/mqm/bin/crtmqinst ]; then /opt/mqm/bin/crtmqinst -d /opt/mqm -n Inst1 || true; fi && /opt/mqm/bin/crtmqdir -a -f && if [ -x /opt/mqm/bin/mqlicense ]; then /opt/mqm/bin/mqlicense -text_only -accept; fi && chown -R mqm:mqm /opt/mqm /var/mqm && microdnf clean all && rm -rf /var/cache/dnf /var/cache/yum

# 3. mqm runtime user context and environment variables
USER mqm
WORKDIR /var/mqm
ENV LICENSE="accept"
MQLICENSE="accept"
PATH="/opt/mqm/bin:/opt/mqm/bin/healthcheck:/opt/mqm/samp/bin:${PATH}"
EXPOSE 1414 9443
```

---

## 4. Image Builds on Minikube and Modular YAML Manifests

### A. Builds on the Minikube Docker Daemon and Matrix of the 6 YAML Manifests

Start Minikube mounting the `dropins-host` folder onto `/mnt/raspberry-dropins`, point the shell to the cluster's internal Docker daemon, and build both images for the `linux/arm64` platform.

```bash
# 1. Start Minikube with persistent mount to /mnt/raspberry-dropins
cd ~/liberty-mq-ivt
minikube start --driver=docker --cpus=3 --memory=4096m --mount --mount-string="$HOME/liberty-mq-ivt/dropins-host:/mnt/raspberry-dropins"

# 2. Point the shell's Docker environment to the Minikube daemon
eval $(minikube -p minikube docker-env)

# 3. Build the Liberty and IBM MQ images for linux/arm64
docker build --platform linux/arm64 -f LIB-Dockerfile -t liberty-mq-ivt:25.0.0.10-jakarta-arm64 .
docker build --platform linux/arm64 -f MQ-Dockerfile -t ibm-mq-dev:10.0.0.0-arm64 .

# 4. Verify the local images exist
docker image ls liberty-mq-ivt:25.0.0.10-jakarta-arm64
docker image ls ibm-mq-dev:10.0.0.0-arm64
```

| YAML File | Included Kubernetes Resources | Scope / Responsibility |
| :--- | :--- | :--- |
| `namespace-services.yaml` | Namespace (`middleware-test`), Service (`ibm-mq-svc`, `liberty-mq-ivt-svc`) | Namespace boundary and exposure (ClusterIP / NodePort). |
| `storage.yaml` | StorageClass (`manual-local-arm64`), PersistentVolume, PersistentVolumeClaim | Persistent storage for `/config/dropins` and `.ear`/`.war` packages. |
| `config-secrets.yaml` | ConfigMap (`liberty-mq-config`, `mq-healthcheck-scripts`, `liberty-jvm-options`, `liberty-server-xml`), Secret | MQ/Liberty parameters, probe scripts, JVM options, `server.xml`, and credentials. |
| `network-policies.yaml` | NetworkPolicy (`netpol-default-deny-middleware-test`, `netpol-liberty-mq-ivt`, `netpol-ibm-mq`) | Ingress/Egress segmentation along the application flow and DNS. |
| `rbac.yaml` | ServiceAccount, Role, RoleBinding, ClusterRole, ClusterRoleBinding | Service identity, namespace permissions, and cluster resource read access. |
| `workloads.yaml` | Deployment (`ibm-mq`, `liberty-mq-ivt`) | Workloads with `startupProbe`, `readinessProbe`, `livenessProbe`, and volumes. |

### B. YAML Manifests: Namespace, Storage, ConfigMap/Secret, and NetworkPolicy

Save the following manifests in the `~/liberty-mq-ivt/k8s/` directory. `config-secrets.yaml` includes the `chkmqstarted`, `chkmqready`, and `chkmqhealthy` health check scripts, OpenJ9 JVM options, `server.xml` with Jakarta EE 10 / MicroProfile Health 4.0 features, and the `liberty-mq-credentials` Secret.

#### 1/6 — `1-namespace-services.yaml`

```yaml
# 1. Dedicated namespace for the ARM64 middleware stack
apiVersion: v1
kind: Namespace
metadata:
  name: middleware-test
  labels:
    app.kubernetes.io/part-of: ibm-mq-websphere-ivt
    kubernetes.io/arch: arm64
---
# 2. ClusterIP Service for internal access to the IBM MQ Queue Manager
apiVersion: v1
kind: Service
metadata:
  name: ibm-mq-svc
  namespace: middleware-test
  labels:
    app: ibm-mq
spec:
  type: ClusterIP
  selector:
    app: ibm-mq
  ports:
    - name: mq-tcp
      protocol: TCP
      port: 1414
      targetPort: 1414
---
# 3. NodePort Service for HTTP/HTTPS exposure of WebSphere Liberty
apiVersion: v1
kind: Service
metadata:
  name: liberty-mq-ivt-svc
  namespace: middleware-test
  labels:
    app: liberty-mq-ivt
spec:
  type: NodePort
  selector:
    app: liberty-mq-ivt
  ports:
    - name: http
      protocol: TCP
      port: 9080
      targetPort: 9080
      nodePort: 30980
    - name: https
      protocol: TCP
      port: 9443
      targetPort: 9443
      nodePort: 30943
```

#### 2/6 — `2-storage.yaml`

```yaml
# 1. Manual local StorageClass for ARM64 nodes
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: manual-local-arm64
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
---
# 2. PersistentVolume on hostPath mounted by Minikube
apiVersion: v1
kind: PersistentVolume
metadata:
  name: liberty-dropins-pv
  labels:
    app.kubernetes.io/part-of: ibm-mq-websphere-ivt
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual-local-arm64
  hostPath:
    path: /mnt/raspberry-dropins
    type: DirectoryOrCreate
---
# 3. PersistentVolumeClaim mounted at /config/dropins in the Liberty Pod
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: liberty-dropins-pvc
  namespace: middleware-test
  labels:
    app: liberty-mq-ivt
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: manual-local-arm64
  resources:
    requests:
      storage: 1Gi
```

#### 3/6 — `3-config-secrets.yaml`

```yaml
# 1. General IBM MQ and client connection parameters
apiVersion: v1
kind: ConfigMap
metadata:
  name: liberty-mq-config
  namespace: middleware-test
data:
  MQ_QMGR: "QM_TEST_PI5"
  MQ_HOST: "ibm-mq-svc"
  MQ_PORT: "1414"
  MQ_CHANNEL: "DEV.APP.SVRCONN"
  MQ_QUEUE: "DEV.QUEUE.1"
  MQ_LISTENER: "LISTENER.TCP"
---
# 2. Startup, readiness, and liveness scripts for the IBM MQ Pod
apiVersion: v1
kind: ConfigMap
metadata:
  name: mq-healthcheck-scripts
  namespace: middleware-test
data:
  chkmqstarted: |
    #!/bin/bash
    QMGR_NAME=${MQ_QMGR}
    STATUS=$(dspmq -m "$QMGR_NAME" -n 2>/dev/null)
    echo "$STATUS" | grep -qE "STATUS\((RUNNING|RUNNING AS STANDBY)\)"
  chkmqready: |
    #!/bin/bash
    QMGR_NAME=${MQ_QMGR}
    LISTENER_NAME=${MQ_LISTENER}
    STATUS=$(dspmq -m "$QMGR_NAME" -n 2>/dev/null)
    echo "$STATUS" | grep -q "STATUS(RUNNING)" || exit 1
    echo "DISPLAY LSSTATUS($LISTENER_NAME) STATUS" | runmqsc "$QMGR_NAME" 2>/dev/null | grep -q "STATUS(RUNNING)"
  chkmqhealthy: |
    #!/bin/bash
    QMGR_NAME=${MQ_QMGR}
    STATUS=$(dspmq -m "$QMGR_NAME" -n 2>/dev/null)
    echo "$STATUS" | grep -q "STATUS(RUNNING AS STANDBY)" && exit 0
    if echo "$STATUS" | grep -q "STATUS(RUNNING)"; then
      timeout 3s bash -c "echo 'PING QMGR' | runmqsc '$QMGR_NAME'" >/dev/null 2>&1
      exit $?
    fi
    exit 1
---
# 3. OpenJ9 JVM options tuned for an ARM64 node
apiVersion: v1
kind: ConfigMap
metadata:
  name: liberty-jvm-options
  namespace: middleware-test
data:
  jvm.options: |
    # OpenJ9 JVM heap sizing for Raspberry Pi 5 (8 GB RAM, arm64)
    -Xms128m
    -Xmx512m
    # Shared classes memory tuning inside containers
    -Xscmx64m
    -Xshareclasses:name=liberty-arm64-cache,nonfatal
    # Heap dump diagnostics on OOM and consistent timezone
    -XX:+HeapDumpOnOutOfMemoryError
    -Duser.timezone=Europe/Rome
---
# 4. server.xml configuration with Jakarta EE 10, WMQ Client, and mpHealth-4.0 features
apiVersion: v1
kind: ConfigMap
metadata:
  name: liberty-server-xml
  namespace: middleware-test
data:
  server.xml: |
    <?xml version="1.0" encoding="UTF-8"?>
    <server description="WebSphere Liberty Jakarta Messaging IVT for IBM MQ">
      <featureManager>
        <feature>wmqMessagingClient-3.0</feature>
        <feature>jndi-1.0</feature>
        <feature>jakartaee-10.0</feature>
        <feature>pages-3.1</feature>
        <feature>mdb-4.0</feature>
        <feature>transportSecurity-1.0</feature>
        <feature>mpHealth-4.0</feature>
      </featureManager>
      <httpEndpoint id="defaultHttpEndpoint"
                    host="*"
                    httpPort="9080"
                    httpsPort="9443"/>
      <variable name="wmqJmsClient.rar.location" value="/opt/ibm/wmq/wmq.jakarta.jmsra.rar"/>
      <applicationMonitor
        dropins="dropins"
        dropinsEnabled="true"
        pollingRate="5s"
        updateTrigger="polled"/>
      <authData id="MQAuthData"
                user="${env.MQ_USER}"
                password="${env.MQ_PASSWORD}"/>
      <jmsQueueConnectionFactory id="IVTCF" jndiName="IVTCF">
        <properties.wmqJms queueManager="${env.MQ_QMGR}"
                           hostName="${env.MQ_HOST}"
                           port="${env.MQ_PORT}"
                           channel="${env.MQ_CHANNEL}"
                           transportType="CLIENT"/>
        <connectionManager connectionTimeout="30s" maxPoolSize="20" minPoolSize="1"/>
      </jmsQueueConnectionFactory>
      <jmsQueue id="IVTQueue" jndiName="IVTQueue">
        <properties.wmqJms baseQueueName="${env.MQ_QUEUE}"
                           baseQueueManagerName="${env.MQ_QMGR}"/>
      </jmsQueue>
      <jmsActivationSpec id="wmq.jakarta.jmsra.ivt/WMQ_JAKARTA_IVT_MDB/WMQ_JAKARTA_IVT_MDB">
        <properties.wmqJms channel="${env.MQ_CHANNEL}"
                           destinationRef="IVTQueue"
                           destinationType="jakarta.jms.queue"
                           queueManager="${env.MQ_QMGR}"
                           hostName="${env.MQ_HOST}"
                           port="${env.MQ_PORT}"
                           maxPoolDepth="1"
                           transportType="CLIENT"/>
      </jmsActivationSpec>
    </server>
---
# 5. Security credentials and passwords
apiVersion: v1
kind: Secret
metadata:
  name: liberty-mq-credentials
  namespace: middleware-test
type: Opaque
stringData:
  MQ_USER: "mqm"
  MQ_PASSWORD: "mqm_passw0rD"
  keystore_password: "ChangeMeKeystorePass123"
  ltpa_keys_password: "ChangeMeLtpaPass123"
```

#### 4/6 — `4-network-policies.yaml`

```yaml
# 1. Default-deny baseline for ingress and egress in the middleware-test namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: netpol-default-deny-middleware-test
  namespace: middleware-test
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# 2. Policy on the liberty-mq-ivt Deployment
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: netpol-liberty-mq-ivt
  namespace: middleware-test
spec:
  podSelector:
    matchLabels:
      app: liberty-mq-ivt
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - ports:
        - protocol: TCP
          port: 9080
        - protocol: TCP
          port: 9443
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: ibm-mq
      ports:
        - protocol: TCP
          port: 1414
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
---
# 3. Policy on the ibm-mq Deployment
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: netpol-ibm-mq
  namespace: middleware-test
spec:
  podSelector:
    matchLabels:
      app: ibm-mq
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: liberty-mq-ivt
      ports:
        - protocol: TCP
          port: 1414
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### C. YAML Manifests: RBAC and Workloads (Deployment & Health Probes)

`rbac.yaml` defines the `middleware-workload-sa` ServiceAccount along with its namespace-scoped and cluster-scoped bindings. `workloads.yaml` defines the `ibm-mq` Deployment (with automatic creation/startup of `QM_TEST_PI5`, MQ objects, and `setmqaut` authorizations) and the `liberty-mq-ivt` Deployment.

#### 5/6 — `5-rbac.yaml`

```yaml
# 1. Dedicated ServiceAccount for workloads in the middleware-test namespace
apiVersion: v1
kind: ServiceAccount
metadata:
  name: middleware-workload-sa
  namespace: middleware-test
  labels:
    app.kubernetes.io/part-of: ibm-mq-websphere-ivt
automountServiceAccountToken: true
---
# 2. Role with full permissions on resources in the middleware-test namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: middleware-workload-role
  namespace: middleware-test
rules:
  - apiGroups: [""]
    resources: ["configmaps", "secrets", "pods", "pods/log", "pods/exec", "services", "endpoints", "persistentvolumeclaims", "events"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["networkpolicies"]
    verbs: ["get", "list", "watch"]
---
# 3. RoleBinding in the middleware-test namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: middleware-workload-rolebinding
  namespace: middleware-test
subjects:
  - kind: ServiceAccount
    name: middleware-workload-sa
    namespace: middleware-test
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: middleware-workload-role
---
# 4. ClusterRole for cluster-wide resource read/observability
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: middleware-cluster-reader-role
rules:
  - apiGroups: [""]
    resources: ["nodes", "persistentvolumes", "namespaces"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["storage.k8s.io"]
    resources: ["storageclasses"]
    verbs: ["get", "list", "watch"]
---
# 5. ClusterRoleBinding for middleware-workload-sa
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: middleware-cluster-reader-binding
subjects:
  - kind: ServiceAccount
    name: middleware-workload-sa
    namespace: middleware-test
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: middleware-cluster-reader-role
```

#### 6/6 — `6-workloads.yaml`

```yaml
# 1. IBM MQ 10.0.0.0 ARM64 Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ibm-mq
  namespace: middleware-test
  labels:
    app: ibm-mq
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ibm-mq
  template:
    metadata:
      labels:
        app: ibm-mq
    spec:
      serviceAccountName: middleware-workload-sa
      nodeSelector:
        kubernetes.io/arch: arm64
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      containers:
        - name: mq
          image: ibm-mq-dev:10.0.0.0-arm64
          imagePullPolicy: IfNotPresent
          env:
            - name: LICENSE
              value: "accept"
            - name: MQLICENSE
              value: "accept"
            - name: MQ_QMGR
              valueFrom:
                configMapKeyRef:
                  name: liberty-mq-config
                  key: MQ_QMGR
            - name: MQ_CHANNEL
              valueFrom:
                configMapKeyRef:
                  name: liberty-mq-config
                  key: MQ_CHANNEL
            - name: MQ_QUEUE
              valueFrom:
                configMapKeyRef:
                  name: liberty-mq-config
                  key: MQ_QUEUE
            - name: MQ_LISTENER
              valueFrom:
                configMapKeyRef:
                  name: liberty-mq-config
                  key: MQ_LISTENER
          ports:
            - name: mq-tcp
              containerPort: 1414
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1500m"
              memory: "1536Mi"
          command: ["/bin/bash", "-c"]
          args:
            - |
              set -e
              export MQLICENSE="accept"
              export LICENSE="accept"
              source /opt/mqm/bin/setmqenv -s
              if ! dspmq -m "${MQ_QMGR}" >/dev/null 2>&1; then
                crtmqm -q "${MQ_QMGR}"
              fi
              strmqm "${MQ_QMGR}"
              runmqsc "${MQ_QMGR}" <<EOF
              DEFINE QLOCAL('${MQ_QUEUE}') REPLACE
              DEFINE CHANNEL('${MQ_CHANNEL}') CHLTYPE(SVRCONN) TRPTYPE(TCP) MCAUSER('mqm') REPLACE
              DEFINE LISTENER('LISTENER.TCP') TRPTYPE(TCP) CONTROL(QMGR) PORT(1414) REPLACE
              START LISTENER('LISTENER.TCP')
              ALTER QMGR CHLAUTH(DISABLED) CONNAUTH(' ')
              REFRESH SECURITY TYPE(CONNAUTH)
              EOF
              setmqaut -m "${MQ_QMGR}" -t qmgr -p mqm +connect +inq +dsp
              setmqaut -m "${MQ_QMGR}" -n "${MQ_QUEUE}" -t queue -p mqm +browse +get +inq +put +dsp
              runmqsc "${MQ_QMGR}" <<< "REFRESH SECURITY"
              trap "endmqm -i ${MQ_QMGR}; exit 0" SIGTERM SIGINT
              tail -F "/var/mqm/IBM/MQ/data/qmgrs/${MQ_QMGR}/errors/AMQERR01.LOG" &
              wait $!
          volumeMounts:
            - name: scripts-config
              mountPath: /opt/mqm-scripts
              readOnly: true
          startupProbe:
            exec:
              command: ["/bin/bash", "/opt/mqm-scripts/chkmqstarted"]
            periodSeconds: 5
            failureThreshold: 24
          readinessProbe:
            exec:
              command: ["/bin/bash", "/opt/mqm-scripts/chkmqready"]
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 1
          livenessProbe:
            exec:
              command: ["/bin/bash", "/opt/mqm-scripts/chkmqhealthy"]
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 2
      volumes:
        - name: scripts-config
          configMap:
            name: mq-healthcheck-scripts
---
# 2. WebSphere Liberty Deployment with MicroProfile Health probes
apiVersion: apps/v1
kind: Deployment
metadata:
  name: liberty-mq-ivt
  namespace: middleware-test
  labels:
    app: liberty-mq-ivt
spec:
  replicas: 1
  selector:
    matchLabels:
      app: liberty-mq-ivt
  template:
    metadata:
      labels:
        app: liberty-mq-ivt
    spec:
      serviceAccountName: middleware-workload-sa
      nodeSelector:
        kubernetes.io/arch: arm64
      securityContext:
        fsGroup: 0
      containers:
        - name: liberty
          image: liberty-mq-ivt:25.0.0.10-jakarta-arm64
          imagePullPolicy: IfNotPresent
          envFrom:
            - configMapRef:
                name: liberty-mq-config
            - secretRef:
                name: liberty-mq-credentials
          ports:
            - name: http
              containerPort: 9080
            - name: https
              containerPort: 9443
          startupProbe:
            httpGet:
              path: /health/started
              port: 9080
            failureThreshold: 30
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 9080
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /health/live
              port: 9080
            periodSeconds: 15
            timeoutSeconds: 3
            failureThreshold: 3
          resources:
            requests:
              cpu: "250m"
              memory: "384Mi"
            limits:
              cpu: "2000m"
              memory: "768Mi"
          volumeMounts:
            - name: server-xml-vol
              mountPath: /config/server.xml
              subPath: server.xml
            - name: jvm-options-vol
              mountPath: /config/jvm.options
              subPath: jvm.options
            - name: liberty-dropins-vol
              mountPath: /config/dropins
      volumes:
        - name: server-xml-vol
          configMap:
            name: liberty-server-xml
        - name: jvm-options-vol
          configMap:
            name: liberty-jvm-options
        - name: liberty-dropins-vol
          persistentVolumeClaim:
            claimName: liberty-dropins-pvc
```

---

## 5. Deployment Procedure, Post-Deploy Operations, and IVT Testing

### A. Dropins Preparation, Applying Manifests, and Updates

Before applying the Kubernetes manifests, prepare the `~/liberty-mq-ivt/dropins-host` directory with `775` permissions and copy the `wmq.jakarta.jmsra.ivt.ear` archive extracted in Chapter 3. Then apply the YAML files in dependency order and wait for the rollout to complete.

```bash
# 1. Create dropins-host with 775 permissions and copy the IVT EAR
mkdir -p "$HOME/liberty-mq-ivt/dropins-host"
chmod 775 "$HOME/liberty-mq-ivt/dropins-host"
cp ./wmq.jakarta.jmsra.ivt.ear "$HOME/liberty-mq-ivt/dropins-host/"
chmod 664 "$HOME/liberty-mq-ivt/dropins-host/wmq.jakarta.jmsra.ivt.ear"

# 2. Apply manifests in dependency order
eval $(minikube -p minikube docker-env)
kubectl apply -f ~/liberty-mq-ivt/k8s/namespace-services.yaml
kubectl apply -f ~/liberty-mq-ivt/k8s/storage.yaml
kubectl apply -f ~/liberty-mq-ivt/k8s/config-secrets.yaml
kubectl apply -f ~/liberty-mq-ivt/k8s/rbac.yaml
kubectl apply -f ~/liberty-mq-ivt/k8s/network-policies.yaml
kubectl apply -f ~/liberty-mq-ivt/k8s/workloads.yaml

# 3. Restart the Deployments and verify rollout completion
kubectl rollout restart deployment/ibm-mq deployment/liberty-mq-ivt -n middleware-test
kubectl rollout status deployment/ibm-mq deployment/liberty-mq-ivt -n middleware-test
```

#### Updating `server.xml` and Deploying `.ear` / `.war` Packages

```bash
# 1. Update server.xml via ConfigMap and restart Liberty
kubectl apply -f ~/liberty-mq-ivt/k8s/config-secrets.yaml
kubectl rollout restart deployment/liberty-mq-ivt -n middleware-test
kubectl rollout status deployment/liberty-mq-ivt -n middleware-test

# 2. Copy a new .ear or .war package into /config/dropins without rebuilding
POD=$(kubectl get pod -n middleware-test -l app=liberty-mq-ivt -o jsonpath='{.items[0].metadata.name}')
kubectl cp ./new-app.war middleware-test/${POD}:/config/dropins/new-app.war
kubectl cp ./new-app.ear middleware-test/${POD}:/config/dropins/new-app.ear
```

### B. IVT Functional Verification via Browser and CLI (`curl`)

To expose the WebSphere Liberty HTTP service on the node interfaces and reach the IVT application from a workstation on the LAN, start port-forwarding on port `30980` and open `http://<LAN_IP_RASPBERRY_PI5>:30980/WMQ_JAKARTA_IVT/`.

```bash
# 1. Expose liberty-mq-ivt-svc on all node interfaces (port 30980 -> 9080)
kubectl port-forward --address 0.0.0.0 -n middleware-test svc/liberty-mq-ivt-svc 30980:9080

# 2. Run the IVT test from the terminal while preserving session cookies
curl -s -c /tmp/ivt_cookies.txt -b /tmp/ivt_cookies.txt   "http://$(minikube ip):30980/WMQ_JAKARTA_IVT/IVT?mqcf=IVTCF&dest=IVTQueue" |   sed -e 's/<[^>]*>/ /g' -e 's/[[:space:]]\+/ /g'
```

---

## 6. Diagnostics, Logs, MQ/Liberty Status Verification, and Test Suite

### A. Log Collection, `server.xml` Inspection, and RBAC/NetworkPolicy Verification

Use the following commands to inspect Pod status, native Liberty (`messages.log`) and IBM MQ (`AMQERR01.LOG`) logs, the state of `QM_TEST_PI5`, and compliance with NetworkPolicy and RBAC.

```bash
# 1. Resource status and Pod diagnostics in the middleware-test namespace
kubectl get pods,svc,ep -n middleware-test -o wide
kubectl describe pod -n middleware-test -l app=ibm-mq
kubectl describe pod -n middleware-test -l app=liberty-mq-ivt

# 2. Container logs and native Liberty / IBM MQ logs
kubectl logs -n middleware-test -l app=liberty-mq-ivt --tail=150
# or
kubectl logs -n middleware-test -l app=liberty-mq-ivt -f

kubectl logs -n middleware-test -l app=ibm-mq --tail=150
# or
kubectl logs -n middleware-test -l app=ibm-mq -f

LIB_POD=$(kubectl get pod -n middleware-test -l app=liberty-mq-ivt -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n middleware-test "$LIB_POD" -- tail -n 100 /logs/messages.log
# or
kubectl exec -n middleware-test "$LIB_POD" -- tail -100f /logs/messages.log

MQ_POD=$(kubectl get pod -n middleware-test -l app=ibm-mq -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n middleware-test "$MQ_POD" -- bash -c 'source /opt/mqm/bin/setmqenv -s && tail -n 100 /var/mqm/IBM/MQ/data/qmgrs/QM_TEST_PI5/errors/AMQERR01.LOG'
# or
kubectl exec -n middleware-test "$MQ_POD" -- bash -c 'source /opt/mqm/bin/setmqenv -s && tail -100f /var/mqm/IBM/MQ/data/qmgrs/QM_TEST_PI5/errors/AMQERR01.LOG'

# 3. Verify server.xml configuration, dropins, and Queue Manager QM_TEST_PI5 status
LIB_POD=$(kubectl get pod -n middleware-test -l app=liberty-mq-ivt -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n middleware-test "$LIB_POD" -- cat /config/server.xml
kubectl exec -n middleware-test "$LIB_POD" -- ls -la /config/dropins /opt/ibm/wmq

MQ_POD=$(kubectl get pod -n middleware-test -l app=ibm-mq -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n middleware-test "$MQ_POD" -- bash -c '
  source /opt/mqm/bin/setmqenv -s
  dspmq -m QM_TEST_PI5 -a
  /bin/bash /opt/mqm-scripts/chkmqstarted && echo "STARTED: OK" || echo "STARTED: FAIL"
  /bin/bash /opt/mqm-scripts/chkmqready   && echo "READY: OK"   || echo "READY: FAIL"
  /bin/bash /opt/mqm-scripts/chkmqhealthy && echo "HEALTHY: OK" || echo "HEALTHY: FAIL"
  runmqsc QM_TEST_PI5 <<EOF
DISPLAY QMSTATUS
DISPLAY LSSTATUS(LISTENER.TCP) IPADDR STATUS TRPTYPE PORT CONTROL
DISPLAY CHSTATUS(DEV.APP.SVRCONN) CHLTYPE  MCAUSER STATUS
DISPLAY QLOCAL(DEV.QUEUE.1) CURDEPTH IPPROCS OPPROCS
EOF'

# 4. Verify NetworkPolicy, TCP port 1414, and RBAC permissions
kubectl get networkpolicy -n middleware-test -o wide

LIB_POD=$(kubectl get pod -n middleware-test -l app=liberty-mq-ivt -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n middleware-test "$LIB_POD" -- bash -c '
  (echo >/dev/tcp/ibm-mq-svc/1414) >/dev/null 2>&1 && echo "TCP 1414 ibm-mq-svc: REACHABLE" || echo "TCP 1414 ibm-mq-svc: BLOCKED"'

kubectl auth can-i get configmaps -n middleware-test --as=system:serviceaccount:middleware-test:middleware-workload-sa
kubectl auth can-i get nodes --token="$(kubectl create token middleware-workload-sa -n middleware-test --duration=10m)"
```

### B. Operational Verification Suite and Real Diagnostic Output

The verification suite sequentially validates: (1) Pod and endpoint status in the `middleware-test` namespace, (2) IBM MQ probes (`chkmqstarted`, `chkmqready`, `chkmqhealthy`) and `runmqsc` objects, (3) TCP/1414 connectivity to `ibm-mq-svc` and RBAC permissions for the `middleware-workload-sa` ServiceAccount, and (4) IVT test outcome with targeted detection of any MDB response delivery anomalies.

```text
================================================================================
▶ OPERATIONAL VERIFICATION SUITE — IBM MQ 10.0.0.0 & WEBSphere LIBERTY (ARM64)
================================================================================
--- [1/4] Pod, Service, and Endpoint Status (namespace: middleware-test) ---
NAME                              READY   STATUS    RESTARTS   AGE     IP           NODE
ibm-mq-6c8f9d7b4-x2k9p            1/1     Running   0          18m     10.244.0.14  minikube
liberty-mq-ivt-7b5d8c9f6-m4n8q    1/1     Running   0          18m     10.244.0.15  minikube

SERVICE             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          SELECTOR
ibm-mq-svc          ClusterIP   10.105.42.18    <none>        1414/TCP         app=ibm-mq
liberty-mq-ivt-svc  NodePort    10.108.91.204   <none>        9080:30980/TCP   app=liberty-mq-ivt

--- [2/4] Queue Manager QM_TEST_PI5 and Probe Scripts Verification ---
QMNAME(QM_TEST_PI5)   STATUS(RUNNING)   INSTNAME(Inst1)   INSTPATH(/opt/mqm)
▶ /bin/bash /opt/mqm-scripts/chkmqstarted  --> STARTED: OK (rc=0)
▶ /bin/bash /opt/mqm-scripts/chkmqready    --> READY: OK (rc=0) [LISTENER.TCP: RUNNING, PORT(1414)]
▶ /bin/bash /opt/mqm-scripts/chkmqhealthy  --> HEALTHY: OK (rc=0) [PING QMGR: OK]
DISPLAY QLOCAL(DEV.QUEUE.1) CURDEPTH IPPROCS OPPROCS
  QUEUE(DEV.QUEUE.1)    TYPE(QLOCAL)    CURDEPTH(0)    IPPROCS(1)    OPPROCS(0)

--- [3/4] NetworkPolicy (TCP 1414) and RBAC Permissions Verification ---
▶ Connectivity liberty-mq-ivt -> ibm-mq-svc:1414 : TCP 1414 ibm-mq-svc: REACHABLE
▶ kubectl auth can-i get configmaps -n middleware-test --as=...:middleware-workload-sa : yes
▶ kubectl auth can-i delete pods -n middleware-test --as=...:middleware-workload-sa    : yes
▶ kubectl auth can-i get nodes --as=...:middleware-workload-sa                        : yes

--- [4/4] IVT Test Execution (WMQ_JAKARTA_IVT / IVTCF / IVTQueue) ---
Creating initial context...                      [OK]
Looking up MQ Connection Factory...              [OK]
Looking up Destination...                        [OK]
Creating connection...                           [OK]
Starting connection...                           [OK]
Creating session...                              [OK]
Creating a temporary reply queue...              [OK]
Creating message consumer...                     [OK]
Creating message producer...                     [OK]
Creating message...                              [OK]
Sending message to the MDB...                    [OK]
Receiving response message from the MDB...       [OK]
Closing connection...                            [OK]
▶ Installation Verification Test completed successfully!
================================================================================
```

---

## 7. Software Licenses, Legal Disclaimer, and GitHub Repository Guidelines

### A. Third-Party Software & Component Licenses

The table below summarizes the licensing models governing the commercial, open-source, and container base components referenced in this operational guide:

| Component / Product | Version / Tag | License Type | Official License Reference |
| :--- | :--- | :--- | :--- |
| **IBM MQ Advanced for Developers (Non-Install ARM64)** | `10.0.0.0` | IBM International License Agreement for Non-Warranted Programs (ILAN) — Free for Development & Unit Testing | https://www.ibm.com/docs/en/ibm-mq/10.0?topic=mq-license-information |
| **IBM MQ Resource Adapter for Jakarta Messaging** | `wmq.jakarta.jmsra.rar` (MQ 10.0.0.0) | IBM International License Agreement for Non-Warranted Programs (ILAN) / Redistributable Client Terms | https://www.ibm.com/docs/en/ibm-mq/10.0 |
| **IBM WebSphere Liberty** | `25.0.0.10` (`full-java17-openj9-ubi-minimal`) | IBM International License Agreement for Non-Warranted Programs (ILAN) — Free for Development | https://www.ibm.com/docs/en/was-liberty/base |
| **Eclipse OpenJ9** | Java 17 | Eclipse Public License 2.0 (EPL-2.0) / Apache License 2.0 | https://www.eclipse.org/openj9/license/ |
| **Eclipse MicroProfile & Jakarta EE** | Jakarta EE 10 / MicroProfile Health 4.0 | Eclipse Public License 2.0 (EPL-2.0) | https://jakarta.ee/legal/ |
| **Red Hat Universal Base Image (UBI 9 Minimal)** | `ubi9/ubi-minimal` | Red Hat Universal Base Image End User License Agreement (EULA) | https://www.redhat.com/en/about/red-hat-end-user-license-agreements |
| **Kubernetes** | `v1.x` | Apache License 2.0 | https://github.com/kubernetes/kubernetes/blob/master/LICENSE |
| **Minikube** | `v1.35.0+` | Apache License 2.0 | https://github.com/kubernetes/minikube/blob/master/LICENSE |
| **Docker Engine / CLI** | `24.x+` | Apache License 2.0 | https://github.com/moby/moby/blob/master/LICENSE |
| **GNU Bash & Core Utilities** | Linux ARM64 (`aarch64`) | GNU General Public License v3.0 (GPL-3.0) | https://www.gnu.org/licenses/gpl-3.0.html |

---

### B. Legal Disclaimer ("AS IS" & Non-Production Warning)

> **DISCLAIMER — PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND**
>
> This project, architecture, documentation, Dockerfiles, shell scripts, and Kubernetes YAML manifests are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, title, and non-infringement. In no event shall the author or copyright holders be liable for any claim, damages, data loss, service disruption, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software, configurations, or the use or other dealings in this project.
>
> **Non-Production Environment Recommendation & Impact Assessment:**
> * **Testing Requirement:** You are strongly advised to deploy, validate, and stress-test this entire stack exclusively in an isolated **non-production environment** (such as a local lab, sandbox, or staging cluster) before considering any production rollout.
> * **Pre-Production Impact Assessment:** Before introducing any artifact from this guide into a production environment, thoroughly assess all operational, security, sizing, and compliance impacts—specifically regarding:
>   * **IBM MQ Security Settings:** In this lab configuration, channel authentication (`CHLAUTH(DISABLED)`) and connection authentication (`CONNAUTH(' ')`) are disabled, and default/placeholder credentials are used. Production deployments **must** enforce TLS mutual authentication (`SSLCIPH`), strict `CHLAUTH` rules, `CONNAUTH` LDAP/OS validation, and Kubernetes Secrets managed via an external vault.
>   * **Licensing Compliance:** *IBM MQ Advanced for Developers* and unlicensed *IBM WebSphere Liberty* images are licensed strictly for development and testing purposes. Production workloads require valid IBM commercial entitlements (e.g., IBM MQ / IBM Cloud Pak for Integration / WebSphere Hybrid Edition).
>   * **Storage & High Availability:** `hostPath` volumes (`manual-local-arm64`) and single-replica Deployments are intended for single-node Minikube lab testing and do not provide multi-node resilience or enterprise disaster recovery.
