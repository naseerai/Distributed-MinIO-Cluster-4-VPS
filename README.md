
# Distributed MinIO Cluster (4 VPS) — Setup & Ops Documentation

## 1) Goal / What we achieved

We successfully deployed a **4-node distributed MinIO cluster** across **4 VPS** using Docker Compose, with **2 disks per node** (total 8 drives).
All nodes report **ready = 200**, meaning the cluster is healthy and serving.

**Nodes**

* **minio1** → `72.60.221.158`
* **minio2** → `178.16.137.196`
* **minio3** → `38.242.216.156`
* **minio4** → `192.210.241.34`

**Ports**

* **9000/tcp** → S3 API
* **9001/tcp** → MinIO Console

**MinIO Version (Pinned)**

* `quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z`
  (Pinning prevents checksum mismatch errors.)

---

## 2) Folder Structure (Per Node)

We run compose from a project folder and mount two local data directories:

Example (node1):

```
/root/projects/minio-1/
  ├── docker-compose.yml
  ├── data1/
  └── data2/
```

Similarly:

* node2: `/root/projects/minio-2`
* node3: `/root/projects/minio-3`
* node4: `/root/projects/minio-4`

---

## 3) Final docker-compose.yml (Per Node)

### ✅ Node1 (`/root/projects/minio-1/docker-compose.yml`)

```yaml
services:
  minio:
    image: quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z
    container_name: minio
    hostname: minio1
    command: >
      server http://minio{1...4}:9000/data{1...2}
      --address ":9000"
      --console-address ":9001"
    extra_hosts:
      - "minio1:72.60.221.158"
      - "minio2:178.16.137.196"
      - "minio3:38.242.216.156"
      - "minio4:192.210.241.34"
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: admin
      MINIO_ROOT_PASSWORD: password123
    volumes:
      - ./data1:/data1
      - ./data2:/data2
    restart: unless-stopped
```

### ✅ Node2 (`/root/projects/minio-2/docker-compose.yml`)

Same file, only change:

```yaml
hostname: minio2
```

### ✅ Node3 (`/root/projects/minio-3/docker-compose.yml`)

Change:

```yaml
hostname: minio3
```

### ✅ Node4 (`/root/projects/minio-4/docker-compose.yml`)

Change:

```yaml
hostname: minio4
```

> Note: Keep everything else identical (image tag, command, extra_hosts, ports, env, volumes).

---

## 4) Firewall (All Nodes)

Open required ports:

```bash
ufw allow 9000/tcp
ufw allow 9001/tcp
ufw reload
ufw status
```

---

## 5) Installation / Bring-up Commands (Per Node)

### 5.1 Create data directories + permissions

Run inside each node’s folder (example node1):

```bash
cd /root/projects/minio-1
mkdir -p data1 data2
chmod -R 777 data1 data2
```

### 5.2 Remove old MinIO containers + images (optional cleanup)

This removes any previous MinIO containers and cached images:

```bash
docker compose down -v
docker rm -f minio 2>/dev/null || true

docker images | awk '$1=="quay.io/minio/minio"{print $3}' | xargs -r docker rmi -f
docker image prune -f
```

### 5.3 Pull pinned version + start

```bash
docker pull quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z
docker compose up -d
docker logs -f minio
```

---

## 6) Health Verification (Cluster Confirmations)

### 6.1 Live endpoint (quick)

Returns **200 OK** with empty body:

```bash
curl -m 3 -i http://<NODE_IP>:9000/minio/health/live | head -n 1
```

### 6.2 Ready endpoint (strongest confirmation)

✅ This confirmed the distributed cluster formation:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://72.60.221.158:9000/minio/health/ready
curl -s -o /dev/null -w "%{http_code}\n" http://178.16.137.196:9000/minio/health/ready
curl -s -o /dev/null -w "%{http_code}\n" http://38.242.216.156:9000/minio/health/ready
curl -s -o /dev/null -w "%{http_code}\n" http://192.210.241.34:9000/minio/health/ready
```

Expected output:

```
200
200
200
200
```

### 6.3 Console access

Open in browser:

* `http://72.60.221.158:9001`

Login:

* **User:** `admin`
* **Pass:** `password123`

You should see a healthy cluster and shared buckets across nodes.

---

## 7) Why This Working Configuration Works

Key design decisions we used:

1. **Pinned MinIO version** to avoid checksum mismatch.
2. **Single “ellipses” endpoint pattern**:

   ```
   server http://minio{1...4}:9000/data{1...2}
   ```

   This is the cleanest distributed syntax and avoids MinIO’s “all args must have ellipses” parsing issues.
3. `extra_hosts` ensures `minio1..minio4` resolve correctly across all VPS without needing external DNS.
4. Two local volumes (`./data1`, `./data2`) per node provide 8 drives total.

---

# Troubleshooting Guide

## A) “i/o timeout”, “remote disconnected”, “unreachable”

**Meaning:** Node can’t reach another node on port 9000.

**Fix:**

1. On the target node:

```bash
ufw allow 9000/tcp
ufw allow 9001/tcp
ufw status
```

2. Confirm port listening:

```bash
ss -lntp | egrep ':9000|:9001' || true
docker compose ps
```

3. Test from another node:

```bash
curl -m 3 -i http://TARGET_IP:9000/minio/health/live | head -n 1
```

---

## B) “Expected MinIO binary checksum … seen …”

**Meaning:** One node is running a different MinIO build (often from `latest`).

**Fix:**

1. Pin image tag everywhere:

```yaml
image: quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z
```

2. Remove old images and pull again:

```bash
docker compose down -v
docker images | awk '$1=="quay.io/minio/minio"{print $3}' | xargs -r docker rmi -f
docker pull quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z
docker compose up -d
```

---

## C) “Expected MINIO_* environment values across all servers to be same”

**Meaning:** Different nodes had different `MINIO_*` env values (e.g., NODE_NAME/SERVER_URL).

**Fix:**
Only keep shared credentials across all nodes:

```yaml
environment:
  MINIO_ROOT_USER: admin
  MINIO_ROOT_PASSWORD: password123
```

Avoid setting node-specific `MINIO_SERVER_URL` / `MINIO_NODE_NAME`.

---

## D) “drive not found”

**Meaning:** The cluster cannot see a disk path for that node.

**Most common causes:**

1. Running compose from the wrong folder (relative volume path points elsewhere)
2. Data directories missing or not mounted
3. Partial stale state; requires clean reset

**Checks on the problematic node:**

```bash
docker exec -it minio sh -c "ls -la /data1 /data2"
```

**Fix (clean reset on that node):**

```bash
docker compose down -v
sudo rm -rf data1 data2
mkdir -p data1 data2
sudo chmod -R 777 data1 data2
docker compose up -d
```

---

## E) “grid: local host not found in cluster setup”

**Meaning:** MinIO can’t match its local identity to the endpoint list (common with Docker bridge + public IP endpoints).

**Fix:**
Use hostname-based addressing + `extra_hosts` as we did, so MinIO identity matches `minioX`.

---

# Operational Notes / Best Practices

## 1) Keep the config identical

* Same image version
* Same `command` endpoints
* Same credentials
* Same `extra_hosts` list

Only `hostname` changes per node.

## 2) Don’t mix a NAT device in the cluster

We removed Raspberry Pi behind port-forward because MinIO distributed needs stable, bidirectional connectivity. VPS-only is simplest.

## 3) Backups

Distributed MinIO is resilient, but you still need backups for critical buckets (replication or periodic exports).

---

# Quick “All-in-One” Check Commands

### On any node:

```bash
docker compose ps
docker logs --tail=50 minio
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:9000/minio/health/ready
```

### From node1:

```bash
for ip in 72.60.221.158 178.16.137.196 38.242.216.156 192.210.241.34; do
  echo -n "$ip -> "
  curl -s -o /dev/null -w "%{http_code}\n" http://$ip:9000/minio/health/ready
done
```

---

