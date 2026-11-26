# 🚀 Installing IBM MQ and IBM WebSphere in a Kubernetes Cluster

![Architecture](https://img.shields.io/badge/Architecture-linux%2Farm64-blue) ![Platform](https://img.shields.io/badge/Platform-Kubernetes%20%2F%20Minikube-326CE5) ![Middleware](https://img.shields.io/badge/Middleware-IBM%20MQ%2010.0.0.0%20%26%20WebSphere%20Liberty-054ADA) ![Java](https://img.shields.io/badge/Runtime-Jakarta%20EE%2010%20%2F%20OpenJ9-orange)

> Technical design guide, multi-stage containerization (`linux/arm64`), and joint deployment of **IBM WebSphere Liberty** (**Jakarta EE 10** / **WMQ Resource Adapter**) and **IBM MQ 10.0.0.0 Non-Install** on a **Kubernetes** cluster (**Minikube** on **Raspberry Pi 5**).
>
> **Author:** Maurizio Delle Fratte (Lead Infrastructure Specialist) | **Version:** 5.2 | **Date:** November 2026

---

## 📋 Table of Contents

- [📌 Executive Summary & Governance Specifications](#-executive-summary--governance-specifications)
- [🏗️ 1. Introduction and Solution Architecture](#️-1-introduction-and-solution-architecture)
- [📚 2. Regulatory References and Product Documentation](#-2-regulatory-references-and-product-documentation)
- [🧭 3. Architectural Principles and Adopted Best Practices](#-3-architectural-principles-and-adopted-best-practices)
- [📊 4. Resource Sizing: CPU, Memory, and Storage (Minikube)](#-4-resource-sizing-cpu-memory-and-storage-minikube)
- [🐳 5. Dockerfile Definitions and ARM64 Multi-Stage Builds](#-5-dockerfile-definitions-and-arm64-multi-stage-builds)
- [⚙️ 6. Building Container Images on the Minikube Docker Daemon](#️-6-building-container-images-on-the-minikube-docker-daemon)
- [☸️ 7. Deploying Liberty and IBM MQ Workloads on Kubernetes (Minikube)](#️-7-deploying-liberty-and-ibm-mq-workloads-on-kubernetes-minikube)
- [🧪 8. Functional Verification and IVT Testing (Browser and CLI)](#-8-functional-verification-and-ivt-testing-browser-and-cli)
- [⚖️ 9. Intellectual Property, Trademarks, and Licenses](#️-9-intellectual-property-trademarks-and-licenses)

---

## 📌 Executive Summary & Governance Specifications

This document defines the reference architecture and end-to-end operational procedures for the containerized provisioning of **IBM MQ 10.0.0.0** and **IBM WebSphere Liberty** on an `arm64` **Kubernetes** platform. The solution adopts a cloud-native declarative model: externalized configurations via `ConfigMap` (`server.xml` and `jvm.options` mounted via `subPath`), secure credential management via `Secret`, persistence of `.ear`/`.war` application packages via `PersistentVolume`/`PersistentVolumeClaim` on `/config/dropins`, and full functional validation through the **Jakarta Messaging** **Installation Verification Test (IVT)**.

| Document Attribute | Technical Specification & Governance |
| :--- | :--- |
| **Document Title** | Installing IBM MQ and IBM WebSphere in a Kubernetes Cluster |
| **Author** | Maurizio Delle Fratte |
| **Role** | Lead Infrastructure Specialist |
| **Publication Date** | November 2026 |
| **Software Stack** | **IBM WebSphere Liberty** (`full-java17-openj9-ubi-minimal`) & **IBM MQ 10.0.0.0 Non-Install ARM64** |
| **Target Platform** | **Raspberry Pi 5** (8 GB RAM, `linux/arm64` architecture) — **Docker Engine** & **Kubernetes** (**Minikube**) |
| **Namespace Topology** | Namespace: `middleware-test` \| Pods: `liberty-mq-ivt` & `ibm-mq` \| Services: `ibm-mq-svc` (`ClusterIP`) & `liberty-mq-ivt-svc` (`NodePort` `30980`) |
| **MQ Messaging Parameters** | Queue Manager: `QM_TEST_PI5` \| Host: `ibm-mq-svc` \| Port: `1414` \| Channel: `DEV.APP.SVRCONN` \| Queue: `DEV.QUEUE.1` |
| **Configuration Management** | `ConfigMap` `liberty-server-xml` (`/config/server.xml`), `ConfigMap` `liberty-jvm-options` (`/config/jvm.options`), `PV`/`PVC` (`/config/dropins`) |

---

## 🏗️ 1. Introduction and Solution Architecture

This technical note outlines the architectural design, native containerization for the `linux/arm64` (`aarch64`) platform, and orchestrated deployment on a **Kubernetes** (**Minikube**) cluster of a middleware stack composed of **IBM WebSphere Liberty** and **IBM MQ 10.0.0.0** (**Non-Install ARM64** distribution). The implementation is optimized for energy-efficient edge/lab nodes based on **Raspberry Pi 5** (8 GB RAM) and adopts enterprise configuration patterns reproducible in production environments.

Specifically, the architecture cleanly separates the application layer from the configuration and persistence layers: **Docker** images incorporate exclusively the runtime binaries and the **Jakarta Messaging Resource Adapter** (`wmq.jakarta.jmsra.rar`), whereas XML descriptors (`server.xml`), **OpenJ9 JVM** parameters (`jvm.options`), connection variables, and application archives (`.ear`/`.war`) are dynamically injected at runtime via native **Kubernetes** resources (`ConfigMap`, `Secret`, and `PersistentVolumeClaim`).

### A. Topology and Operator Access Flows

The logical topology of Pods in the `middleware-test` namespace uses `liberty-mq-ivt` (**OpenJ9** on `arm64`) and `ibm-mq` (**IBM MQ 10.0.0.0 Non-Install ARM64**), with configuration files mounted via `subPath` (`liberty-server-xml` on `/config/server.xml`, `liberty-jvm-options` on `/config/jvm.options`), environment variables injected from `liberty-mq-config` and `liberty-mq-credentials`, and application binaries persisted on `/config/dropins` via `liberty-dropins-pvc` (`/mnt/raspberry-dropins`).

Internal messaging traffic flows over **JMS / JCA** (`TCP/1414`) from the `liberty-mq-ivt` Pod to the `ibm-mq-svc` `ClusterIP` Service and onward to the `ibm-mq` Pod (`QM_TEST_PI5`, `LISTENER.TCP`, `DEV.APP.SVRCONN`, `DEV.QUEUE.1`). External operator access is provided via `kubectl` (`port-forward --address 0.0.0.0 30980:9080`, `kubectl cp`, and `ConfigMap` updates) or via a LAN browser connecting to `http://<IP_PI5>:30980/WMQ_JAKARTA_IVT/` through the `liberty-mq-ivt-svc` `NodePort` Service (`30980 -> 9080`, `30943 -> 9443`).

### B. Internal Cluster IBM MQ Connection Parameters

Communication between the **WebSphere Liberty** container (**JMS/JCA** client) and the **IBM MQ Queue Manager** occurs exclusively over the internal **Kubernetes** cluster network via DNS resolution of the `ClusterIP` Service:

| MQ Parameter | Configured Value | Architectural Role |
| :--- | :--- | :--- |
| **Queue Manager** | `QM_TEST_PI5` | Identifier of the **Queue Manager** automatically created and started inside the `ibm-mq` Pod. |
| **Host / Endpoint** | `ibm-mq-svc` | DNS name of the **Kubernetes** `ClusterIP` Service exposed in the `middleware-test` namespace. |
| **TCP Port** | `1414` | Listening port of the **IBM MQ** listener (`LISTENER.TCP`) mapped by `ibm-mq-svc` (`MQ_PORT="1414"`). |
| **SVRCONN Channel** | `DEV.APP.SVRCONN` | **IBM MQ** server-connection channel configured for application connections in `CLIENT` mode. |
| **Application Queue** | `DEV.QUEUE.1` | Local **IBM MQ** queue bound to JNDI references `IVTQueue` / `jms/IVTQueue` with **OAM** permissions (`setmqaut`). |

---

## 📚 2. Regulatory References and Product Documentation

- **IBM WebSphere Liberty Documentation**: Configuration of the **Jakarta Messaging Resource Adapter** (`wmqMessagingClient-3.0`, `jakartaee-10.0`, `pages-3.1`, `mdb-4.0`, `jndi-1.0`, `transportSecurity-1.0`), image build lifecycle using `RUN features.sh` and `RUN configure.sh`, dynamic environment variable resolution (`${env.MQ_PORT}`), uniqueness of the `jndiName` attribute, and diagnostics for message codes `CWWKG0031E`, `CWWKG0074E`, `CWWKG0076W`, `J2CA7001I`, `J2CA7022W`, and `CNTR4016W`.
- **IBM MQ 10.0.0.0 Documentation**: Installation and verification of the **Resource Adapter for Jakarta Messaging** on **WebSphere Liberty** (*Verifying an IBM MQ resource adapter for Jakarta Messaging installation deployed using the WebSphere Liberty IBM MQ messaging provider*), `wmq.jakarta.jmsra.rar` and `wmq.jakarta.jmsra.ivt.ear` packages, non-interactive license acceptance (`mqlicense -text_only -accept`, `MQLICENSE=accept`), and handling of code `AMQ7171E`.
- **Kubernetes & Minikube Documentation**: Declarative management of `ConfigMap` (selective mounting via `subPath`), `Secret`, `hostPath` `PersistentVolume` / `PersistentVolumeClaim`, rolling update strategies (`kubectl rollout restart`), and service exposure via `NodePort` and `kubectl port-forward --address 0.0.0.0`.

---

## 🧭 3. Architectural Principles and Adopted Best Practices

- **Uniqueness of JNDI References (`CWWKG0031E` / `CWWKG0074E` Prevention)**: In **WebSphere Liberty**, every `jndiName` attribute must be unique across the entire server scope. Centralized definition of `IVTCF`, `jms/IVTCF`, `IVTQueue`, and `jms/IVTQueue` within a single `server.xml` managed via `ConfigMap` eliminates redefinition conflicts, XML parsing errors, and runtime `NameNotFoundException` errors during **IVT** application lookups.
- **Image Immutability and Configuration Separation**: The `server.xml` and `jvm.options` files are not baked into **Docker** layers; instead, they are mounted from the `liberty-server-xml` `ConfigMap` onto `/config/server.xml` and from the `liberty-jvm-options` `ConfigMap` onto `/config/jvm.options` using `subPath`. This approach allows modifying JVM parameters or JMS resources without rebuilding container images.
- **Dynamic Updating of Application Artifacts (`.ear` / `.war`)**: The `/config/dropins` directory is backed by a `PersistentVolumeClaim` (`liberty-dropins-pvc`) linked to the **Raspberry Pi 5** host via a **Minikube** mount, while also supporting direct file transfers via `kubectl cp`. Polling configured on `<applicationMonitor>` enables automatic hot-deployment of application packages.
- **Hardening and Secure Credential Management**: MQ credentials (`MQ_USER`, `MQ_PASSWORD`) and **Liberty** cryptographic keys (`keystore_password`, `ltpa_keys_password`) are segregated inside the `liberty-mq-credentials` `Secret` and exposed to containers exclusively as environment variables.

---

## 📊 4. Resource Sizing: CPU, Memory, and Storage (Minikube)

The following table details the resource allocation profile (`Requests`, `Limits`, and **OpenJ9 JVM** Heap parameters) calibrated for stable execution of the stack on a **Raspberry Pi 5** (8 GB RAM) running a **Minikube** cluster:

| Component / Workload | Allocation & Technical Parameters (Minikube ARM64) |
| :--- | :--- |
| **WebSphere Liberty Pod (`liberty-mq-ivt`)** | OpenJ9 JVM Heap: `-Xms128m` `-Xmx512m` \| Shared Classes: `-Xscmx64m` \| Requests: `384Mi` RAM / `250m` CPU \| Limits: `768Mi` RAM / `2000m` CPU |
| **IBM MQ Pod (`ibm-mq`)** | Requests: `512Mi` RAM / `250m` CPU \| Limits: `1536Mi` RAM / `1500m` CPU \| TCP Listener Port: `1414` |
| **Minikube Node Configuration** | `minikube start --driver=docker --cpus=3 --memory=4096m --mount --mount-string="$HOME/liberty-mq-ivt/dropins-host:/mnt/raspberry-dropins"` |
| **Estimated Overall Footprint** | Total cluster RAM consumption: ~`4.0–4.5 GB` (out of `8 GB` physical) \| Image and volume storage footprint: ~`2.8–3.8 GB` |

---

## 🐳 5. Dockerfile Definitions and ARM64 Multi-Stage Builds

Both container images are engineered for the `linux/arm64` architecture starting from the official **IBM MQ 10.0.0.0 Advanced for Developers Non-Install** package for **Linux ARM64**.

### A. `LIB-Dockerfile` (IBM WebSphere Liberty ARM64)

The **WebSphere Liberty** Dockerfile uses a multi-stage build: the `builder` stage extracts the **Jakarta Resource Adapter** (`wmq.jakarta.jmsra.rar`) and the verification application (`wmq.jakarta.jmsra.ivt.ear`) from the **IBM MQ** archive; the `runtime` stage installs **Liberty** features via `RUN features.sh`, copies the artifacts with non-root ownership (`UID 1001`), and finalizes the image using `RUN configure.sh`.

```dockerfile
# syntax=docker/dockerfile:1.6
FROM icr.io/appcafe/websphere-liberty:full-java17-openj9-ubi-minimal AS builder
USER root

# 1. Install extraction utilities and prepare staging directories
RUN microdnf install -y --nodocs tar gzip findutils \
    && mkdir -p /tmp/mq-dl /tmp/wmq-stage /tmp/dropins-stage

# 2. Extract the Jakarta Resource Adapter (RAR) and the IVT application (EAR)
COPY 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz /tmp/mq-dl/
RUN cd /tmp/mq-dl \
    && tar -xzf 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz \
    && RAR_SRC=$(find /tmp/mq-dl -name "wmq.jakarta.jmsra.rar" -type f | head -n 1) \
    && EAR_SRC=$(find /tmp/mq-dl -name "wmq.jakarta.jmsra.ivt.ear" -type f | head -n 1) \
    && test -n "$RAR_SRC" -a -s "$RAR_SRC" \
    && test -n "$EAR_SRC" -a -s "$EAR_SRC" \
    && cp "$RAR_SRC" /tmp/wmq-stage/wmq.jakarta.jmsra.rar \
    && cp "$EAR_SRC" /tmp/dropins-stage/wmq.jakarta.jmsra.ivt.ear \
    && rm -rf /tmp/mq-dl \
    && microdnf clean all \
    && rm -rf /var/cache/dnf /var/cache/yum /tmp/dnf*

FROM icr.io/appcafe/websphere-liberty:full-java17-openj9-ubi-minimal AS runtime
USER root

# 3. Configure non-root permissions (UID 1001) and install Liberty features
RUN mkdir -p /opt/ibm/wmq /config/dropins /config-override \
    && chown -R 1001:0 /opt/ibm/wmq /config /config-override
RUN features.sh

# 4. Copy artifacts from builder stage and finalize image
COPY --from=builder --chown=1001:0 /tmp/wmq-stage/wmq.jakarta.jmsra.rar /opt/ibm/wmq/wmq.jakarta.jmsra.rar
COPY --from=builder --chown=1001:0 /tmp/dropins-stage/wmq.jakarta.jmsra.ivt.ear /config/dropins/wmq.jakarta.jmsra.ivt.ear
RUN configure.sh && rm -rf /output/workarea /tmp/*

USER 1001
CMD ["/opt/ibm/wlp/bin/server", "run", "defaultServer"]
EXPOSE 9080 9443
```

### B. `MQ-Dockerfile` (IBM MQ 10.0.0.0 Non-Install ARM64)

The **IBM MQ** Dockerfile builds a minimal image based on **Red Hat UBI 9** (`ubi-minimal`), provisioning the `mqm` system user (`UID/GID 1000`), initializing the `/var/mqm` data directory tree via `crtmqdir`, and automatically accepting the **IBM MQ** license.

```dockerfile
# syntax=docker/dockerfile:1.6
FROM registry.access.redhat.com/ubi9/ubi-minimal AS mq-arm64
USER root

# 1. Install system dependencies and create mqm user/group (UID/GID 1000)
RUN microdnf install -y --nodocs tar gzip findutils bash procps shadow-utils which \
    && groupadd --system --gid 1000 mqm \
    && useradd --system --uid 1000 --gid mqm --home-dir /var/mqm mqm \
    && mkdir -p /opt/mqm /var/mqm /tmp/mq-download /tmp/mq-unpack

# 2. Unpack IBM MQ binaries, initialize /var/mqm, and accept license
COPY 10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz /tmp/mq-download/
RUN tar -xzf /tmp/mq-download/10.0.0.0-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz -C /tmp/mq-unpack \
    && CRT_BIN=$(find /tmp/mq-unpack -path "*/bin/crtmqdir" -type f | head -n 1) \
    && test -n "$CRT_BIN" -a -x "$CRT_BIN" \
    && MQ_SRC_DIR=$(dirname "$(dirname "$CRT_BIN")") \
    && cp -a "$MQ_SRC_DIR"/. /opt/mqm/ \
    && rm -rf /tmp/mq-download /tmp/mq-unpack \
    && test -x /opt/mqm/bin/crtmqdir \
    && if [ -x /opt/mqm/bin/crtmqinst ]; then /opt/mqm/bin/crtmqinst -d /opt/mqm -n Inst1 || true; fi \
    && /opt/mqm/bin/crtmqdir -a -f \
    && if [ -x /opt/mqm/bin/mqlicense ]; then /opt/mqm/bin/mqlicense -text_only -accept; fi \
    && chown -R mqm:mqm /opt/mqm /var/mqm \
    && microdnf clean all \
    && rm -rf /var/cache/dnf /var/cache/yum

USER mqm
WORKDIR /var/mqm
ENV LICENSE="accept" \
    MQLICENSE="accept" \
    PATH="/opt/mqm/bin:/opt/mqm/samp/bin:${PATH}"
EXPOSE 1414 9443
```

---

## ⚙️ 6. Building Container Images on the Minikube Docker Daemon

To make container images immediately available to the **Minikube** `kubelet` without relying on an external container registry, image builds are executed directly against the internal **Docker** daemon of the **Minikube** node.

### Operational Procedure for Building and Verifying ARM64 Images

Start the **Minikube** cluster with the host directory mount intended for `dropins` packages, configure the current shell's **Docker** environment variables, and build both images:

```bash
# 1. Navigate to the working directory and start Minikube with hostPath mount
cd ~/liberty-mq-ivt
minikube start --driver=docker --cpus=3 --memory=4096m --mount --mount-string="$HOME/liberty-mq-ivt/dropins-host:/mnt/raspberry-dropins"

# 2. Point the current Docker CLI to Minikube's internal daemon
eval $(minikube -p minikube docker-env)

# 3. Build the ARM64 images for WebSphere Liberty and IBM MQ
docker build --platform linux/arm64 -f LIB-Dockerfile -t liberty-mq-ivt:25.0.0.10-jakarta-arm64 .
docker build --platform linux/arm64 -f MQ-Dockerfile -t ibm-mq-dev:10.0.0.0-arm64 .

# 4. Verify the presence of the built images in Minikube's local registry
docker image ls liberty-mq-ivt:25.0.0.10-jakarta-arm64
docker image ls ibm-mq-dev:10.0.0.0-arm64
```

---

## ☸️ 7. Deploying Liberty and IBM MQ Workloads on Kubernetes (Minikube)

### A. Modular Kubernetes Manifests (Grouped by `kind`)

To facilitate modular lifecycle management, configuration auditing, and independent updates, the declarative **Kubernetes** configuration for the `middleware-test` stack is split into seven distinct manifest files grouped by resource `kind`:

| Manifest File | Kubernetes `kind` | Managed Resources & Purpose |
| :--- | :--- | :--- |
| `01-namespace.yaml` | `Namespace` | Creates the isolated `middleware-test` namespace for all stack workloads. |
| `02-configmap.yaml` | `ConfigMap` | Externalizes MQ parameters (`liberty-mq-config`), JVM options (`liberty-jvm-options`), and Liberty server configuration (`liberty-server-xml`). |
| `03-secret.yaml` | `Secret` | Stores sensitive MQ credentials (`MQ_USER`, `MQ_PASSWORD`) and Liberty cryptographic passwords (`liberty-mq-credentials`). |
| `04-persistentvolume.yaml` | `PersistentVolume` | Defines the cluster-scoped `hostPath` storage volume (`liberty-dropins-pv`) mapped to `/mnt/raspberry-dropins`. |
| `05-persistentvolumeclaim.yaml` | `PersistentVolumeClaim` | Binds the `1Gi` `ReadWriteMany` volume claim (`liberty-dropins-pvc`) for `/config/dropins`. |
| `06-deployment.yaml` | `Deployment` | Provisions and initializes the `ibm-mq` Queue Manager container and the `liberty-mq-ivt` application server container. |
| `07-service.yaml` | `Service` | Exposes internal TCP port `1414` via `ClusterIP` (`ibm-mq-svc`) and external HTTP/HTTPS ports via `NodePort` (`liberty-mq-ivt-svc`). |

#### 1. `01-namespace.yaml` (`kind: Namespace`)

Defines the `middleware-test` namespace to isolate all **IBM MQ** and **WebSphere Liberty** resources within the cluster.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: middleware-test
```

#### 2. `02-configmap.yaml` (`kind: ConfigMap`)

Contains three `ConfigMap` definitions: `liberty-mq-config` (MQ connection environment variables), `liberty-jvm-options` (**OpenJ9** heap and shared classes tuning), and `liberty-server-xml` (the complete **WebSphere Liberty** `server.xml` descriptor with **Jakarta Messaging** features and unique JNDI bindings).

```yaml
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
---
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
    # Shared classes cache optimization in containers
    -Xscmx64m
    -Xshareclasses:name=liberty-arm64-cache,nonfatal
    # OOM heap dump diagnostics and consistent timezone
    -XX:+HeapDumpOnOutOfMemoryError
    -Duser.timezone=Europe/Rome
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: liberty-server-xml
  namespace: middleware-test
data:
  server.xml: |
    <?xml version="1.0" encoding="UTF-8"?>
    <server description="WebSphere Liberty Jakarta Messaging IVT per IBM MQ">
      <featureManager>
        <feature>wmqMessagingClient-3.0</fea