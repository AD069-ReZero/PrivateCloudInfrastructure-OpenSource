# Ceph Distributed Storage Setup (`vmstore` RBD Pool)

This guide documents the troubleshooting and deployment workflow used to merge `310 GiB` of storage from each of the three Proxmox VE nodes (`PVE1`, `PVE2`, `PVE3`) into a unified Ceph BlueStore RBD pool (`vmstore`).

---

## Target Architecture

```text
310 GiB LV on PVE1 ──► OSD.0 ──┐
310 GiB LV on PVE2 ──► OSD.1 ──┼──► BlueStore OSDs ──► Ceph Pool: vmstore (~930 GiB raw)
310 GiB LV on PVE3 ──► OSD.2 ──┘                        (size = 1, min_size = 1, RBD)
```

> [!CAUTION]
> **No Data Replication (`size = 1`):** This configuration prioritizes raw capacity (~930 GiB total) over redundancy. Because each object has only one copy, an OSD or node failure will make data on that OSD unavailable or cause data loss. Use `size = 3` / `min_size = 2` for fault-tolerant workloads.

---

## Phase 1: Fixing Ceph CLI Discovery on Secondary Nodes (`PVE2`)

When `ceph -c /etc/pve/ceph.conf -s` succeeded on `PVE2` while plain `ceph -s` failed, `PVE2` was already part of the cluster but lacked the default `/etc/ceph/ceph.conf` path.

1. Create `/etc/ceph` and symlink Proxmox's cluster-wide Ceph configuration (do **not** re-initialize Ceph):

   ```bash
   mkdir -p /etc/ceph
   ln -s /etc/pve/ceph.conf /etc/ceph/ceph.conf
   ls -l /etc/ceph/ceph.conf
   # Expected: /etc/ceph/ceph.conf -> /etc/pve/ceph.conf
   ```

2. Verify cluster connectivity and authentication from `PVE2`:

   ```bash
   ceph -s
   ceph auth get client.bootstrap-osd
   ```

   At this stage (with only `OSD.0` on `pve1` up), `HEALTH_WARN: OSD count 1 < osd_pool_default_size 3` is expected.

---

## Phase 2: Provisioning BlueStore OSDs (`OSD.1` on `PVE2`, `OSD.2` on `PVE3`)

Run the following steps on `PVE2` to create `osd.1`, then repeat on `PVE3` for `osd.2` (verifying each node reaches `up`/`in` before moving to the next).

1. **Create a 310 GB thin-provisioned Logical Volume:**

   ```bash
   lvcreate -V 310G -T pve/data -n loop-storage
   lvs -o lv_name,lv_size,lv_attr,lv_path pve
   # Expected: loop-storage   310.00g   ...   /dev/pve/loop-storage
   ```

2. **Verify `ceph-volume` detects the block device as available:**

   ```bash
   ceph-volume inventory /dev/pve/loop-storage
   # Confirm: available: True
   ```

3. **Ensure bootstrap-osd keyrings are present:**

   ```bash
   mkdir -p /var/lib/ceph/bootstrap-osd
   ceph auth get client.bootstrap-osd -o /etc/pve/priv/ceph.client.bootstrap-osd.keyring
   ceph auth get client.bootstrap-osd -o /var/lib/ceph/bootstrap-osd/ceph.keyring

   ls -l /etc/pve/priv/ceph.client.bootstrap-osd.keyring
   ls -l /var/lib/ceph/bootstrap-osd/ceph.keyring
   ```

4. **Create and activate the BlueStore OSD:**

   ```bash
   ceph-volume lvm create --bluestore --data /dev/pve/loop-storage
   # Expected: ceph-volume lvm create successful / activate successful for osd ID: 1
   ```

5. **Verify OSD topology and cluster status:**

   ```bash
   ceph osd tree
   ceph -s
   ```

   Once `PVE1`, `PVE2`, and `PVE3` are all provisioned, `ceph -s` should report:

   ```text
   3 osds: 3 up, 3 in
   ```

---

## Phase 3: Creating the `vmstore` RBD Pool (`size = 1`)

Run these commands once from any cluster node (e.g., `PVE1`):

1. **Confirm all 3 OSDs are `up` and `in`:**

   ```bash
   ceph osd tree
   ceph -s
   ```

2. **Create the pool:**

   ```bash
   ceph osd pool create vmstore 32
   ceph osd pool ls
   ```

3. **Configure replication size to `1` (no replication):**

   ```bash
   ceph osd pool set vmstore size 1
   ceph osd pool set vmstore min_size 1

   ceph osd pool get vmstore size       # Expected: size: 1
   ceph osd pool get vmstore min_size   # Expected: min_size: 1
   ```

4. **Enable RBD for Proxmox VM/container disk storage:**

   ```bash
   ceph osd pool application enable vmstore rbd
   rbd pool init vmstore
   ```

5. **Add to Proxmox VE:**
   Register `vmstore` in Proxmox (**Datacenter → Storage → Add → RBD**) so VMs and containers can provision disks from the ~930 GiB pooled capacity.

---

## Security Hygiene Note

If `ceph auth get client.bootstrap-osd` output is ever captured in screenshots or shared logs, treat the `client.bootstrap-osd` key as compromised and rotate the CephX key after OSD provisioning completes.
