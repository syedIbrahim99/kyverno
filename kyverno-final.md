

# **Cosign + Kyverno Image Verification Demo (Private Registry)**
---

## **1. Environment Setup**

### **Machines**

| Role   | IP Address     |
| ------ | -------------- |
| Master | 192.168.30.201 |
| Worker | 192.168.30.202 |

---

## **2. Kubernetes Cluster Setup**

* Install Kubernetes on both master and worker.
* Ensure Kubernetes version is **v1.32** (required for Kyverno ImageValidatingPolicy).

---

## **3. Worker Node Setup (192.168.30.202)**

### **Install Required Tools**

* Docker
* Cosign

---

## **4. Cosign Installation**

### **Install Cosign**

```bash
wget https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
chmod +x cosign-linux-amd64
sudo mv cosign-linux-amd64 /usr/local/bin/cosign
```

### **Verify Installation**

```bash
cosign version
```

---

## **5. Generate Cosign Key Pair**

```bash
mkdir cosign-works
cd cosign-works

cosign generate-key-pair
```

**Generated Files:**

* `cosign.key` (Private Key)
* `cosign.pub` (Public Key)

---

## **6. Setup Private Docker Registry**

```bash
sudo mkdir -p /tmp/privaterepo

docker run -d -p 5000:5000 \
  --restart=always \
  -v /tmp/privaterepo:/var/lib/registry \
  --name privaterepo registry
```

---

### **Docker Daemon Configuration**

Edit:

```bash
sudo nano /etc/docker/daemon.json
```

Add:

```json
{
  "insecure-registries": ["http://192.168.30.202:5000"],
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
```

Restart Docker:

```bash
sudo systemctl restart docker
```

---

### **Update Hosts File**

```bash
sudo nano /etc/hosts
```

Add:

```
192.168.30.202  privaterepo.com
```

---

### **Login to Registry**

```bash
docker login 192.168.30.202:5000
username: eminds
Password: Eminds@1
```

---

## **7. Image Signing & Verification**

### **Pull and Push Signed Image**

```bash
docker pull python:3.11-alpine

docker tag python:3.11-alpine 192.168.30.202:5000/python:signed-v1

docker push 192.168.30.202:5000/python:signed-v1
```

---

### **Get Image Digest**

```bash
docker inspect 192.168.30.202:5000/python:signed-v1 | grep 192.168.30.202
```

---

### **Cosign Login**

```bash
cosign login privaterepo.com:5000 -u eminds -p Eminds@1
```

---

### **Sign Image**

```bash
cosign sign --key cosign.key --allow-http-registry 192.168.30.202:5000/python@sha256:<digest>
```

---

### **Verify Signed Image**

```bash
cosign verify --key cosign.pub --allow-http-registry 192.168.30.202:5000/python:signed-v1
```

**Output:**

```
Verification for 192.168.30.202:5000/python:signed-v1 --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The signatures were verified against the specified public key

[{"critical":{"identity":{"docker-reference":"192.168.30.202:5000/python:signed-v1"},"image":{"docker-manifest-digest":"sha256:a3f5fd4ce3adead6336ca2f69f4589b41c7b24317e451e4048116cbd6d761be4"},"type":"https://sigstore.dev/cosign/sign/v1"},"optional":{}}]
```

---

### **Unsigned Image**

```bash
docker pull ubuntu

docker tag ubuntu:latest 192.168.30.202:5000/ubuntu:unsigned-v1

docker push 192.168.30.202:5000/ubuntu:unsigned-v1
```

---

### **Verify Unsigned Image**

```bash
cosign verify --key cosign.pub \
  --allow-http-registry \
  192.168.30.202:5000/ubuntu:unsigned-v1
```

**Output:**

```
Error: no signatures found
error during command execution: no signatures found
```

---

## **8. Containerd Configuration (Worker)**

Edit:

```bash
sudo nano /etc/containerd/config.toml
```

### **Add Registry Config**

```toml
disabled_plugins = []
imports = []
oom_score = 0
plugin_dir = ""
required_plugins = []
root = "/var/lib/containerd"
state = "/run/containerd"
temp = ""
version = 2

[cgroup]
  path = ""

[debug]
  address = ""
  format = ""
  gid = 0
  level = ""
  uid = 0

[grpc]
  address = "/run/containerd/containerd.sock"
  gid = 0
  max_recv_message_size = 16777216
  max_send_message_size = 16777216
  tcp_address = ""
  tcp_tls_ca = ""
  tcp_tls_cert = ""
  tcp_tls_key = ""
  uid = 0

[metrics]
  address = ""
  grpc_histogram = false

[plugins]

  [plugins."io.containerd.gc.v1.scheduler"]
    deletion_threshold = 0
    mutation_threshold = 100
    pause_threshold = 0.02
    schedule_delay = "0s"
    startup_delay = "100ms"

  [plugins."io.containerd.grpc.v1.cri"]
    cdi_spec_dirs = ["/etc/cdi", "/var/run/cdi"]
    device_ownership_from_security_context = false
    disable_apparmor = false
    disable_cgroup = false
    disable_hugetlb_controller = true
    disable_proc_mount = false
    disable_tcp_service = true
    drain_exec_sync_io_timeout = "0s"
    enable_cdi = false
    enable_selinux = false
    enable_tls_streaming = false
    enable_unprivileged_icmp = false
    enable_unprivileged_ports = false
    ignore_deprecation_warnings = []
    ignore_image_defined_volumes = false
    image_pull_progress_timeout = "5m0s"
    image_pull_with_sync_fs = false
    max_concurrent_downloads = 3
    max_container_log_line_size = 16384
    netns_mounts_under_state_dir = false
    restrict_oom_score_adj = false
    sandbox_image = "registry.k8s.io/pause:3.8"
    selinux_category_range = 1024
    stats_collect_period = 10
    stream_idle_timeout = "4h0m0s"
    stream_server_address = "127.0.0.1"
    stream_server_port = "0"
    systemd_cgroup = false
    tolerate_missing_hugetlb_controller = true
    unset_seccomp_profile = ""

    [plugins."io.containerd.grpc.v1.cri".cni]
      bin_dir = "/opt/cni/bin"
      conf_dir = "/etc/cni/net.d"
      conf_template = ""
      ip_pref = ""
      max_conf_num = 1
      setup_serially = false

    [plugins."io.containerd.grpc.v1.cri".containerd]
      default_runtime_name = "runc"
      disable_snapshot_annotations = true
      discard_unpacked_layers = false
      ignore_blockio_not_enabled_errors = false
      ignore_rdt_not_enabled_errors = false
      no_pivot = false
      snapshotter = "overlayfs"

      [plugins."io.containerd.grpc.v1.cri".containerd.default_runtime]
        base_runtime_spec = ""
        cni_conf_dir = ""
        cni_max_conf_num = 0
        container_annotations = []
        pod_annotations = []
        privileged_without_host_devices = false
        privileged_without_host_devices_all_devices_allowed = false
        runtime_engine = ""
        runtime_path = ""
        runtime_root = ""
        runtime_type = ""
        sandbox_mode = ""
        snapshotter = ""

        [plugins."io.containerd.grpc.v1.cri".containerd.default_runtime.options]

      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]

        [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
          base_runtime_spec = ""
          cni_conf_dir = ""
          cni_max_conf_num = 0
          container_annotations = []
          pod_annotations = []
          privileged_without_host_devices = false
          privileged_without_host_devices_all_devices_allowed = false
          runtime_engine = ""
          runtime_path = ""
          runtime_root = ""
          runtime_type = "io.containerd.runc.v2"
          sandbox_mode = "podsandbox"
          snapshotter = ""

          [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
            BinaryName = ""
            CriuImagePath = ""
            CriuPath = ""
            CriuWorkPath = ""
            IoGid = 0
            IoUid = 0
            NoNewKeyring = false
            NoPivotRoot = false
            Root = ""
            ShimCgroup = ""
            SystemdCgroup = true

      [plugins."io.containerd.grpc.v1.cri".containerd.untrusted_workload_runtime]
        base_runtime_spec = ""
        cni_conf_dir = ""
        cni_max_conf_num = 0
        container_annotations = []
        pod_annotations = []
        privileged_without_host_devices = false
        privileged_without_host_devices_all_devices_allowed = false
        runtime_engine = ""
        runtime_path = ""
        runtime_root = ""
        runtime_type = ""
        sandbox_mode = ""
        snapshotter = ""

        [plugins."io.containerd.grpc.v1.cri".containerd.untrusted_workload_runtime.options]

    [plugins."io.containerd.grpc.v1.cri".image_decryption]
      key_model = "node"

    [plugins."io.containerd.grpc.v1.cri".registry]
      config_path = ""

      [plugins."io.containerd.grpc.v1.cri".registry.auths]

      [plugins."io.containerd.grpc.v1.cri".registry.configs]

[plugins."io.containerd.grpc.v1.cri".registry.configs."192.168.30.202:5000".tls]

[plugins."io.containerd.grpc.v1.cri".registry.configs."192.168.30.202:5000".auth]

      auth = "ZW1pbmRzOkVtaW5kc0Ax"


      [plugins."io.containerd.grpc.v1.cri".registry.headers]

      [plugins."io.containerd.grpc.v1.cri".registry.mirrors]

[plugins."io.containerd.grpc.v1.cri".registry.mirrors."192.168.30.202:5000"]

          endpoint = ["http://192.168.30.202:5000"]

    [plugins."io.containerd.grpc.v1.cri".x509_key_pair_streaming]
      tls_cert_file = ""
      tls_key_file = ""

  [plugins."io.containerd.internal.v1.opt"]
    path = "/opt/containerd"

  [plugins."io.containerd.internal.v1.restart"]
    interval = "10s"

  [plugins."io.containerd.internal.v1.tracing"]

  [plugins."io.containerd.metadata.v1.bolt"]
    content_sharing_policy = "shared"

  [plugins."io.containerd.monitor.v1.cgroups"]
    no_prometheus = false

  [plugins."io.containerd.nri.v1.nri"]
    disable = true
    disable_connections = false
    plugin_config_path = "/etc/nri/conf.d"
    plugin_path = "/opt/nri/plugins"
    plugin_registration_timeout = "5s"
    plugin_request_timeout = "2s"
    socket_path = "/var/run/nri/nri.sock"

  [plugins."io.containerd.runtime.v1.linux"]
    no_shim = false
    runtime = "runc"
    runtime_root = ""
    shim = "containerd-shim"
    shim_debug = false

  [plugins."io.containerd.runtime.v2.task"]
    platforms = ["linux/amd64"]
    sched_core = false

  [plugins."io.containerd.service.v1.diff-service"]
    default = ["walking"]
    sync_fs = false

  [plugins."io.containerd.service.v1.tasks-service"]
    blockio_config_file = ""
    rdt_config_file = ""

  [plugins."io.containerd.snapshotter.v1.aufs"]
    root_path = ""

  [plugins."io.containerd.snapshotter.v1.blockfile"]
    fs_type = ""
    mount_options = []
    root_path = ""
    scratch_file = ""

  [plugins."io.containerd.snapshotter.v1.btrfs"]
    root_path = ""

  [plugins."io.containerd.snapshotter.v1.devmapper"]
    async_remove = false
    base_image_size = ""
    discard_blocks = false
    fs_options = ""
    fs_type = ""
    pool_name = ""
    root_path = ""

  [plugins."io.containerd.snapshotter.v1.native"]
    root_path = ""

  [plugins."io.containerd.snapshotter.v1.overlayfs"]
    mount_options = []
    root_path = ""
    sync_remove = false
    upperdir_label = false

  [plugins."io.containerd.snapshotter.v1.zfs"]
    root_path = ""

  [plugins."io.containerd.tracing.processor.v1.otlp"]

  [plugins."io.containerd.transfer.v1.local"]
    config_path = ""
    max_concurrent_downloads = 3
    max_concurrent_uploaded_layers = 3

    [[plugins."io.containerd.transfer.v1.local".unpack_config]]
      differ = ""
      platform = "linux/amd64"
      snapshotter = "overlayfs"

[proxy_plugins]

[stream_processors]

  [stream_processors."io.containerd.ocicrypt.decoder.v1.tar"]
    accepts = ["application/vnd.oci.image.layer.v1.tar+encrypted"]
    args = ["--decryption-keys-path", "/etc/containerd/ocicrypt/keys"]
    env = ["OCICRYPT_KEYPROVIDER_CONFIG=/etc/containerd/ocicrypt/ocicrypt_keyprovider.conf"]
    path = "ctd-decoder"
    returns = "application/vnd.oci.image.layer.v1.tar"

  [stream_processors."io.containerd.ocicrypt.decoder.v1.tar.gzip"]
    accepts = ["application/vnd.oci.image.layer.v1.tar+gzip+encrypted"]
    args = ["--decryption-keys-path", "/etc/containerd/ocicrypt/keys"]
    env = ["OCICRYPT_KEYPROVIDER_CONFIG=/etc/containerd/ocicrypt/ocicrypt_keyprovider.conf"]
    path = "ctd-decoder"
    returns = "application/vnd.oci.image.layer.v1.tar+gzip"

[timeouts]
  "io.containerd.timeout.bolt.open" = "0s"
  "io.containerd.timeout.metrics.shimstats" = "2s"
  "io.containerd.timeout.shim.cleanup" = "5s"
  "io.containerd.timeout.shim.load" = "5s"
  "io.containerd.timeout.shim.shutdown" = "3s"
  "io.containerd.timeout.task.state" = "2s"

[ttrpc]
  address = ""
  gid = 0
  uid = 0

```

**Restart containerd**:

```bash
sudo systemctl restart containerd
sudo systemctl status containerd
```

---

## **9. Kyverno Installation (Master - 192.168.30.201)**

```bash
kubectl create -f https://github.com/kyverno/kyverno/releases/latest/download/install.yaml
```

Check:

```bash
kubectl get pods -n kyverno -w
```

Pods should run:

```bash
NAME                                             READY   STATUS    RESTARTS      AGE
kyverno-admission-controller-7956f46ff8-2djzm    1/1     Running   0             3m50s
kyverno-background-controller-85757dfc99-hqd95   1/1     Running   0             3m50s
kyverno-cleanup-controller-76b56ddfb6-sw7h5      1/1     Running   0             3m50s
kyverno-reports-controller-6d6f84d459-cjwvt      1/1     Running   0             3m50s
```

---

## **10. Kyverno Policy**

### **imagevalidatingpolicy.yaml**

```yaml
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: enforce-cosign-signed-images
spec:
  validationConfigurations:
    required: true
    verifyDigest: true

  webhookConfiguration:
    timeoutSeconds: 15

  validationActions: [Deny]

  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]

  matchImageReferences:
    - glob: "192.168.30.202:5000/*"

  attestors:
    - name: cosign
      cosign:
        key:
          data: |
            -----BEGIN PUBLIC KEY-----
            <YOUR PUBLIC KEY>
            -----END PUBLIC KEY-----

        ctlog:
          url: https://rekor.sigstore.dev
          insecureIgnoreTlog: true
          insecureIgnoreSCT: true

  validations:
    - expression: >-
        images.containers
        .map(image, verifyImageSignatures(image, [attestors.cosign]))
        .all(result, result > 0)
      message: "❌ Image must be signed using trusted Cosign key"
```

* Image validating policy checks all the images from the privateregistry (192.168.30.202:5000), whether they are signed or not.
* If the image is unsigned, it will block that image.
---

### **Clusterpolicy.yaml**

```bash
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: block-external-images
spec:
  validationFailureAction: Enforce
  rules:
    - name: deny-non-private-registry
      match:
        resources:
          kinds:
            - Pod
      validate:
        message: "❌ Only images from 192.168.30.202:5000 are allowed"
        foreach:
          - list: "request.object.spec.containers"
            deny:
              conditions:
                any:
                  - key: "{{ starts_with(element.image, '192.168.30.202:5000/') }}"
                    operator: Equals
                    value: false
```

* This cluster policy will block all the other pods like public images apart from the privateregistry.

---

## **11. Deployments**

### **Signed Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: signed-nginx
spec:
  containers:
  - name: nginx
    image: 192.168.30.202:5000/python:signed-v1
    imagePullPolicy: Always
    command: ['sleep','infinity']
```

---

### **Unsigned Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: unsigned-nginx
spec:
  containers:
  - name: nginx
    image: 192.168.30.202:5000/ubuntu:unsigned-v1
    imagePullPolicy: Always
    command: ['sleep','infinity']
```

---

### **Public Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: public-pod
spec:
  containers:
  - name: nginx-pod
    image: nginx
    imagePullPolicy: Always
    command: ['sleep','infinity']
```

---

## **12. Apply Image validating policy, Cluster polciy and Test**



```bash
kubectl apply -f imagevalidatingpolicy.yaml
kubectl apply -f Clusterpolicy.yaml
```

```bash
kubectl get ImageValidatingPolicy
NAME                           AGE     READY
enforce-cosign-signed-images   2m18s   true
```

```bash
kubectl get clusterpolicy
NAME                    ADMISSION   BACKGROUND   READY   AGE   MESSAGE
block-external-images   true        true         True    12m   Ready
```



---

### **Deploy Signed Image**

```bash
kubectl apply -f deploy-signed.yaml
```

**Result:**

```
pod/signed-nginx created
```

---

### **Deploy Unsigned Image**

```bash
kubectl apply -f deploy-unsigned.yaml
```

**Result:**

```
Error from server: error when creating "unsigned-pod.yaml": admission webhook "ivpol.validate.kyverno.svc-fail-finegrained-enforce-cosign-signed-images" denied the request: Policy enforce-cosign-signed-images failed: ❌ Image must be signed using trusted Cosign key
```
---

### **Deploy Public Image**

```bash
kubectl apply -f deploy-public.yaml
```

**Result:**


```
Error from server: error when creating "public-pod.yaml": admission webhook "validate.kyverno.svc-fail" denied the request:

resource Pod/default/public-pod was blocked due to the following policies

block-external-images:
  deny-non-private-registry: 'validation failure: ❌ Only images from 192.168.30.202:5000
    are allowed'
```


---

# ✅ **Final Outcome**

| Image Type | Result  |
| ---------- | ------- |
| Signed     | Allowed |
| Unsigned   | Blocked |
| Public     | Blocked |

---

# **Snapshots**


### **Cosign Key validation**

![cosign-verification](cosign-verification.png)

---

### **Image Verification Output** (signed, unsigned, public)

![pods-verification](pods-verification.png)

---

### **Kyverno Admission controller logs**

![admission-controller-logs](admission-controller-logs.png)

---





---

