# TossBox protocol v0.9

v0.9 is additive to v0.8: no field was renumbered or removed. Old agents
simply don't report the new capability flags, so the dashboard never sends
them the new spec fields. Field-level details are in the comments of
[`proto/tossbox/agent/v1/agent.proto`](../proto/tossbox/agent/v1/agent.proto);
this document describes the semantics and sequences.

New in v0.9:

1. **Artifacts**: the dashboard stores everything kept off the node
   (exported backups, captured images); new gRPC service `Artifacts`.
2. **Backup export** (`BackupSpec.export`, `BackupStatus.export`).
3. **Restore from an artifact**, also into a device that doesn't exist on
   the node yet (`RestoreSpec.artifact`).
4. **Complete backups**: a backup includes all state needed to boot (UEFI
   NVRAM, TPM state, firmware/machine metadata).
5. **Image capture** ("save as template") (`DeviceSpec.image_captures`,
   `DeviceStatus.image_captures`), and template images from artifacts
   (`ImageSpec` url `artifact:<id>` + `download_token`).
6. **Resize**: resource changes on existing devices are applied
   (`DriverCapabilities.resize`, `DeviceStatus.applied_resources`,
   `resources_pending`, `resize_error`).
7. **Moving devices / draining nodes**: orchestrated by the dashboard from 2 and 3.
8. **New drivers, backends, families**: these are documented values only.

## 1. Artifacts

An artifact is an immutable blob that the dashboard stores and identifies
with an `artifact_id`, a UUID the dashboard chooses (`[A-Za-z0-9-]`, ≤ 64
characters). It has a **payload** (the bytes transferred) and an
`ArtifactInfo` (metadata). Where and how the dashboard stores payloads
(local directory, S3, restic, ...) is purely a dashboard concern. Agents
only ever talk to the dashboard.

| kind | payload `format` | content |
|---|---|---|
| `ARTIFACT_KIND_BACKUP` | `tar` | backup of one device, as written by the driver |
| `ARTIFACT_KIND_IMAGE` | `qcow2`, `raw`, `vhdx` | a single disk image |
| `ARTIFACT_KIND_IMAGE` | `tar` | multi-file images (LXC rootfs, Android AVD dir, OCI layout, ...) |

`compression` is `""` or `"zstd"` and applies to the **whole payload
stream**. `size_bytes` and `sha256` always refer to the transferred,
compressed bytes. `content_size_bytes` is the size after decompression, so
downloaders can check free space before they start.

### Tar payloads

```
manifest.json          first entry: protojson(ArtifactManifest), ≤ 1 MiB
data/...               driver-defined files, all listed in manifest.files
```

`manifest.json` is written with snake_case names (`protojson`
`UseProtoNames: true`). Readers accept both name styles and ignore unknown
fields (`DiscardUnknown: true`). `ArtifactManifest.version` is currently
`1`. Readers reject other major versions.

For backups, `data/` is the driver's backup directory (what
`Backuper.CreateBackup` stored, plus everything the driver normally keeps
outside it, e.g. Incus snapshots, exported into files). On import, the
driver gets exactly this tree back. The format inside `data/` is
driver-private but must be self-contained: another node with the same
driver, backend and arch must be able to recreate the device from it
together with the `DeviceSpec`.

**Rules for writers:** only regular files and directories. No sparse
entries, links, devices or FIFOs. Use PAX or USTAR headers. Prefer compact
formats (e.g. qcow2) or zstd for disk images, because tar can't express holes.

**Rules readers enforce when extracting (security-relevant):**

- The first entry must be `manifest.json` (regular file, ≤ 1 MiB). All
  other entries must be under `data/`.
- Names must be relative and clean: `path.Clean(name) == name` (a trailing
  `/` on directories is tolerated). Names must not start with `/` and must
  not contain `..`, `.` or empty elements, backslashes or NUL bytes.
  Each element is ≤ 255 bytes and the whole name is ≤ 4096 bytes.
- Only `TypeReg` and `TypeDir` are allowed. Symlinks, hard links,
  character/block devices, FIFOs and GNU sparse/long-link extensions that
  produce anything other than a regular file or directory are rejected.
- Mode is masked to `0777`. Setuid, setgid and sticky bits are dropped.
  uid, gid, uname, gname, xattrs and times are ignored: files belong to
  the agent.
- Names must not repeat. Every regular file must appear in
  `manifest.files` with the same size, and every listed file must appear
  in the tar. Nothing may follow after the last listed file except
  padding and end-of-archive.
- There are limits on the entry count (e.g. 100 000) and the total
  extracted size (≤ the sum of the manifest sizes, and the agent's free
  space minus a reserve).
- Extract into a fresh temporary directory confined with `os.Root` (or
  `openat`-style resolution). Never extract into a path derived from an
  unchecked name. Move the result into place only after the whole stream
  and its sha256 have been verified.
- Readers should write all-zero blocks of large files as holes (sparse).

The tar is only valid if the payload sha256 matched. Verification happens
on the full stream, so extraction must stay provisional (temporary
directory) until the end.

### The `Artifacts` service

```proto
service Artifacts {
  rpc Upload(stream UploadRequest) returns (UploadResponse);
  rpc Download(DownloadRequest) returns (stream DownloadResponse);
}
```

The service runs on the same TLS listener as `NodeControl`. Every call must
present the node's client certificate, which the dashboard checks exactly
like `Connect` (CN = node id, serial must still be valid). Every call must
also present a token from the spec.

**Upload:** one `header` (`artifact_id`, `token`, `ArtifactInfo`, optional
`size_bytes`), then `chunk`s of ≤ 1 MiB (1 048 576 bytes; send exactly
that except for the last chunk), then one `trailer` (`size_bytes`,
`sha256`, `content_size_bytes`), then the client closes its side. The
dashboard:

1. Authenticates the node (mTLS) and the token. The token must be bound to
   this node, this `artifact_id` and the upload direction, and must not
   be expired.
2. Checks the header against what the token was issued for: `kind`, and
   `driver` = the driver of the source device. A mismatch returns
   `INVALID_ARGUMENT`.
3. Enforces the maximum artifact size and the owner's quota while
   receiving (`RESOURCE_EXHAUSTED`). If `header.size_bytes` is set, it is
   checked up front.
4. Computes sha256 and the byte count itself and compares them with the
   trailer (and with `header.size_bytes` if set). A mismatch returns
   `DATA_LOSS`.
5. Commits the artifact atomically only then and returns
   `UploadResponse`. Incomplete uploads are discarded. A newer upload of
   the same incomplete artifact supersedes an older, still-open one.
6. Once an artifact is complete, a further upload with a still-valid token
   returns `ALREADY_EXISTS`. The agent treats that as success, because the
   response of the earlier attempt was lost.

Uploads can't be resumed. A retry starts at byte 0.

**Download:** `DownloadRequest{artifact_id, token, offset}`. The response
is one `header` (`ArtifactInfo`, total `size_bytes`, `sha256`,
`content_size_bytes`, `offset`), then the chunks for
`[offset, size_bytes)`, then the stream ends with OK. To resume, the agent
keeps the bytes it already has and requests from `offset = bytes it has`.
It verifies the total size and the sha256 over the whole payload. If
`ImageSpec.sha256` is set, it must equal the header sha256.

**Status codes** (the agent's reaction is in brackets):

| code | meaning | agent |
|---|---|---|
| `UNAUTHENTICATED` | token unknown, expired, revoked or not bound to this node/artifact/direction (this includes downloads of artifacts that don't exist) | hold: list the artifact in `DeviceStatus.token_rejected_artifacts` and wait for a different token |
| `PERMISSION_DENIED` | node certificate no longer valid | fail the item. The node must re-enroll |
| `ALREADY_EXISTS` | upload: artifact already complete | success |
| `NOT_FOUND` | download: artifact gone (only answered after the token was verified; for an unknown artifact id the dashboard answers `UNAUTHENTICATED` like for a bad token, so ids can't be probed) | fail |
| `OUT_OF_RANGE` | download: offset > size | restart the download at 0 once, then fail |
| `RESOURCE_EXHAUSTED` | size limit or quota | fail |
| `INVALID_ARGUMENT`, `DATA_LOSS`, `FAILED_PRECONDITION` | malformed or not matching | fail |
| `UNAVAILABLE`, `DEADLINE_EXCEEDED`, `ABORTED`, `INTERNAL`, `UNKNOWN` | transient | retry with exponential backoff (e.g. 5 s … 5 min, ≥ 5 attempts). Downloads resume |
| `UNIMPLEMENTED` | dashboard < v0.9 | fail |

### Tokens

- Tokens are opaque strings issued by the dashboard (≤ 1 KiB), with at
  least 128 bits of entropy. The dashboard stores only a hash of each
  token and compares in constant time.
- Each token is bound to **(node id, artifact id, direction)** and has an
  expiry. A sensible lifetime is the expected transfer start delay plus a
  margin, e.g. 24 h. The dashboard also checks the mTLS identity, so a
  leaked token can't be used from another node.
- Tokens are checked when a call starts. A transfer that has started may
  finish after the token expired.
- Tokens reach the agent only in the spec (`ArtifactTarget.upload_token`,
  `ArtifactSource.download_token`, `ImageSpec.download_token`). They are
  secrets: they are never logged and never reported back. If the agent
  persists them at all, it does so with mode 0600.
- **Refreshing:** the dashboard sends a new `ApplyDevice` (with a higher
  `DeviceSpec.revision`) that carries a fresh token for the same
  `artifact_id`. It does so (a) proactively before the old token expires
  while the transfer hasn't finished, and (b) whenever the artifact
  appears in `DeviceStatus.token_rejected_artifacts`. On a token change the
  agent:
  - leaves DONE exports and READY captures alone (no new upload),
  - lets running transfers continue,
  - uses the new token for transfers on hold and for the next attempt,
  - retries a FAILED export (a fresh token is how the dashboard asks for a
    retry). FAILED captures and FAILED restores are not retried this way:
    they need a new capture_id or a new restore revision.
- `Welcome` resends the complete desired state. It should carry current
  tokens for all unfinished transfers.

### Dashboard authorization rules

- The dashboard issues a token only for an artifact that belongs to a
  device on that node (export, capture), or that the device's owner may
  use (restore, template image: own artifacts, shared templates,
  admin-provided images).
- It checks the artifact `kind` against the use: only `BACKUP` for
  restores and only `IMAGE` for template images.
- It enforces per-artifact size limits and per-user quotas. It never
  trusts `ArtifactInfo` from an agent beyond display and compatibility
  checks.
- On `DeleteDevice` or node removal, the dashboard revokes all open tokens
  of that device/node.

## 2. Backup and export

```
dashboard                                   agent
ApplyDevice(backups += {id B, export {A, tok}})
                                            BackupStatus B CREATING,
                                              export {A, PENDING}
                                            BackupStatus B READY,
                                              export {A, UPLOADING, done/total}
                       Artifacts.Upload(A, tok, BACKUP, tar[+zstd]) ...
                                            export {A, DONE, size, sha256}
(optional) ApplyDevice(backups -= B)        local copy deleted, artifact stays
```

- An export can be added to an existing READY backup later. A backup that
  FAILED has its export reported as FAILED.
- Exports run one at a time per device, after backup creation, in the same
  per-device work queue. Status `message` shows progress, e.g. "Uploading
  (42%)".
- A changed `upload_token` doesn't restart a DONE export. A changed
  `artifact_id` starts a new export. Removing `export` cancels a running
  upload.
- The agent persists DONE (in its backup metadata). An agent restart during
  an upload restarts it from 0. A restart while CREATING fails the backup,
  as in v0.8.
- The tar contains everything needed to boot the device on another node
  (feature 4): disks; UEFI variable store (NVRAM) and TPM state where the
  driver uses them; and the driver metadata needed to recreate the device
  (firmware type, secure boot, machine type, disk bus, Android backend
  data, ...). The same applies to local backups and restores. The driver
  also records `ArtifactInfo.params` (e.g. libvirt `firmware`, `tpm`) and
  `min_storage_gb`.
- The backup tar for a device with storage outside the backup directory
  (e.g. Incus snapshots) is produced by the driver. Drivers that can't make
  self-contained artifacts don't report `backup_artifacts`.

## 3. Restore from an artifact

`RestoreSpec{revision, artifact {artifact_id, download_token}}` (with
`backup_id` empty). If both are set, the agent reports a `restore_error`.

Before touching anything, the agent checks compatibility from the
download header:

- `kind == BACKUP`, `format == "tar"`,
- `driver` = the device's driver, `backend` = the device's backend (unless
  the driver documents otherwise), `arch` = the node's `Capabilities.arch`,
- `min_storage_gb ≤ resources.storage_gb`,
- `content_size_bytes` (or `size_bytes`) fits into free storage.

On mismatch the agent aborts the download and changes nothing. It sets
`restore_revision = revision` and `restore_error`, e.g. "artifact is a
lxc/arm64 backup, device is libvirt/x86_64". The dashboard should
pre-check the same rules using the stored `ArtifactInfo` and the node
capabilities, so this is a safety net.

**Existing device:** the agent downloads and verifies the artifact,
extracts it under the tar rules into a temporary location, then restores
as for a local backup (power off, replace disks/state, converge to
`power`) and deletes the temporary copy. The device keeps running while
the artifact downloads.

**Device not on the node yet** (restore after the original was deleted,
off-node restore, move between nodes): when a `DeviceSpec` arrives for an
unknown device and its `restore.revision != 0` with an `artifact`, the
agent creates the device **from the artifact instead of the template
image**:

1. It reports PROVISIONING with progress messages ("Downloading backup
   (42%)", "Restoring").
2. Download, verify, extract (tar rules), compatibility check.
3. The driver creates the device from `data/` (disks, NVRAM, TPM, metadata).
   It does not fetch the template image and does not run guest provisioning
   (no cloud-init seed or unattend for a fresh install).
4. The agent applies everything outside the guest disk from the spec:
   resources (disk grown to `storage_gb` if larger, CPU/RAM), services
   and port forwards, network policy, GPU, license (pool lease), power,
   and readiness checks. Guest-internal settings (users, SSH keys,
   hostname) come from the backup. Drivers may set the hostname best
   effort. The device gets new MAC/IP addresses.
5. Success: `restore_revision = revision`, `restore_error = ""`, normal
   states afterwards.
6. Failure: FAILED with `restore_revision = revision` and `restore_error`.
   Partial state is removed. The agent never falls back to a fresh install.
   A new `restore.revision` (with a fresh token) retries. `DeleteDevice`
   gives up.

Passwords: `ArtifactInfo.password_revision` is taken over only if
`source_device_id == device_id`, for example after a move that kept the
id. Otherwise the restored password counts as revision 0. The dashboard
sets `DeviceSpec.password_revision > 0` for such devices, and drivers with
`password_reset` apply the spec password once the device is ready. Without
`password_reset`, the dashboard must tell the user that the old password
of the source device is active.

Local `backup_id` restores of a device that doesn't exist keep their
v0.8 behaviour. Backups are deleted with the device, so the dashboard
must use an artifact in that case.

## 5. Image capture and artifact templates

`DeviceSpec.image_captures += {capture_id, backup_id?, generalize, target
{artifact_id, upload_token}}`, on drivers with `image_capture`:

1. PENDING → CREATING: the agent copies the source. That is either the
   READY local backup `backup_id`, or the device's current disks. A
   running device is paused or briefly frozen during the copy, as for a
   backup (crash consistent, filesystem consistent with a guest agent).
   **The device doesn't have to be stopped.** The UI recommends stopping it
   for clean images. The device itself is never modified.
2. If `generalize` is set, the agent generalizes the copy offline, best
   effort: machine-id, SSH host keys, cloud-init instance state (so it runs
   again), DHCP leases, logs and histories, the provisioning user's
   password. Windows can't be sysprepped offline; the agent says so in
   `message`.
3. The agent converts the copy into the driver's image format (`qcow2`,
   `raw`, `vhdx`, or `tar` for multi-file images) and compresses it
   (zstd recommended).
4. UPLOADING: `Artifacts.Upload` with kind IMAGE, plus `ArtifactInfo` with
   `arch`, `driver`, `backend`, `family`, `guest_profile`,
   `min_storage_gb`, `generalized`, and `params` (firmware etc.).
5. READY: `size_bytes`, `sha256`, `format`, `compression`, `arch`,
   `min_storage_gb`. Temporary files are deleted. FAILED is terminal: the
   dashboard requests a new capture with a new capture_id.

The dashboard removes captures from the spec after READY or FAILED. A
capture removed while running is cancelled. While the upload token is
rejected, the capture stays UPLOADING (the image is kept) and its artifact
is listed in `token_rejected_artifacts`.

**Using the artifact as a template image:** the dashboard registers the
artifact as a template image and sends `ImageSpec{url:
"artifact:<artifact_id>", format, sha256, download_token}` to nodes whose
arch and driver match. It picks per-arch images: a template may have one
image per arch/driver. The agent downloads with `Artifacts.Download`,
decompresses, verifies and caches it keyed by artifact id. Artifacts are
immutable, so token changes don't invalidate the cache. `tar` images are
extracted under the tar rules. If the token is rejected, the device stays
PROVISIONING and is listed in `token_rejected_artifacts`. A device created
from a generalized image is provisioned normally (cloud-init etc.).

## 6. Resize

`DriverCapabilities.resize = {cpu_ram, cpu_ram_live, disk, disk_live}`.
The agent compares `DeviceSpec.resources` with what the device has:

| device | change | supported | action |
|---|---|---|---|
| stopped | cpu/ram | `cpu_ram` | apply now |
| stopped | storage grow | `disk` | grow disk now |
| running | cpu/ram | `cpu_ram_live` | apply live (hotplug/cgroups) |
| running | storage grow | `disk_live` | grow live (e.g. block resize) |
| running | otherwise | `cpu_ram` / `disk` | pending: `resources_pending = true`, applied at next stop, before the next start |
| any | storage shrink | – | ignored, `resize_error` |
| any | no capability | – | ignored, `resize_error = "driver cannot resize"` |

- If a live change fails, the change stays pending and `resize_error`
  explains why.
- `gpus` isn't changed on existing devices.
- The agent never restarts a device on its own to resize it. If the user
  wants the change now, the dashboard sends power STOPPED and then RUNNING.
- Growing the partition and filesystem inside the guest is the guest's
  job (cloud-init `growpart` at boot). Drivers may do it best effort.
- `DeviceStatus.applied_resources` always reports the current
  configuration. Its `storage_gb` is the virtual disk size.
- Dashboard rule: send changes to running devices only if the driver
  supports them live. Otherwise accept them as pending and show
  "applies at next restart". Capacity checks on the node happen in the
  dashboard before it sends the spec.

## 7. Moving devices and draining nodes

No extra messages are needed. Move device D from node S to node T (same
driver with `backup_artifacts` on T, and the same arch and backend):

1. On S: `ApplyDevice(D, power = STOPPED, backups += {B, export {A, tok}})`.
   Power is applied before backup work, so B is a clean, shut-down backup.
   To minimise downtime, the dashboard can first export a live backup and
   later a final one. Only the final one is restored.
2. Wait for `BackupStatus B READY` and `export DONE`.
3. On T: send a `DeviceSpec` for D (the `device_id` may be kept, because
   agents are independent; keeping it preserves the password revision)
   with the same template and resources, new `public_port`s if needed,
   `power` as before, and `restore {revision: 1, artifact {A, download
   tok}}`. T creates D from A (section 3).
4. Wait until T reports `restore_revision = 1` with no error (and `ready`
   if it should run). Then switch the gateway routing to T.
5. On S: `DeleteDevice(D)`. This deletes the local backups too. The
   dashboard may then delete artifact A or keep it as an off-node backup.
6. On failure in step 3 or 4: `DeleteDevice` on T and power S back on.
   S still has D untouched.

To **drain** a node, run the move for every device whose driver has
`backup_artifacts`. Devices that can't be moved (physical `usb-phone`,
`orchard` Macs, drivers without the flag, or no target with a matching
arch/driver/backend) are listed for the admin, to be deleted or recreated
from their template.

## 8. Drivers, backends, families, arch

These are documented values. Fields stay free-form strings.

- Drivers: `libvirt`, `docker-qemu`, `lxc`, `android`, `orchard`,
  `usb-phone`, plus the new `microvm` (backends `firecracker`,
  `cloud-hypervisor`), `proxmox`, `incus-vm`, `hyperv` (agent on Windows:
  `Capabilities.os = "windows"`).
- Android backends: `cuttlefish`, `redroid`, and the new `emulator` (Android
  Emulator AVDs, including Google Play system images).
- Families: `linux`, `windows`, `android`, `macos`, `ios`, and the new `bsd`.
- `Capabilities.arch` / `ArtifactInfo.arch`: `x86_64` or `arm64`, normalised
  (never `amd64`/`aarch64`). The dashboard picks per-arch template images
  and restores artifacts only on nodes of the same arch.
- `TemplateSpec.guest_profile` is free-form: `cloud-init`,
  `windows-unattend`, `android`, `tart`, `phone`, and new ones such as an
  OpenBSD autoinstall or NixOS profile. A driver that doesn't know a
  profile fails provisioning with a clear message.
- New image formats: `vhdx` (Hyper-V) and `tar` (artifact images).

## Field reference (new in v0.9)

| Where | Field | Meaning |
|---|---|---|
| service | `Artifacts.Upload` / `Download` | artifact transfer (section 1) |
| enum | `ArtifactKind` | BACKUP, IMAGE |
| message | `ArtifactInfo` | content metadata (kind, driver, backend, arch, format, compression, template, source ids, created, min_storage_gb, resources, password_revision, generalized, params, agent_version) |
| message | `ArtifactManifest`, `ArtifactFile` | `manifest.json` of tar payloads |
| messages | `UploadRequest/Header/Trailer/Response`, `DownloadRequest/Response/Header` | transfer framing |
| message | `ArtifactTarget{artifact_id, upload_token}` | upload destination |
| message | `ArtifactSource{artifact_id, download_token}` | download source |
| `DriverCapabilities` | `backup_artifacts` (15) | export and restore-from-artifact incl. new devices |
| `DriverCapabilities` | `image_capture` (16) | image captures and `artifact:` template images |
| `DriverCapabilities` | `resize` (17) `ResizeCapabilities{cpu_ram, cpu_ram_live, disk, disk_live}` | which resource changes are applied |
| `DeviceSpec` | `image_captures` (17) `ImageCaptureSpec{capture_id, backup_id, generalize, target}` | images to capture |
| `BackupSpec` | `export` (2) | upload backup as artifact |
| `RestoreSpec` | `artifact` (3) | restore from artifact, creates the device if missing |
| `ImageSpec` | `download_token` (4) | token for `artifact:` urls |
| `BackupStatus` | `export` (7) `ExportStatus` | export state/progress/result |
| enum | `ExportState` | UNSPECIFIED (none), PENDING, UPLOADING, DONE, FAILED |
| `DeviceStatus` | `image_captures` (15) `ImageCaptureStatus` | capture state/progress/result |
| enum | `CaptureState` | PENDING, CREATING, UPLOADING, READY, FAILED |
| `DeviceStatus` | `applied_resources` (16) | resources the device has now |
| `DeviceStatus` | `resources_pending` (17) | spec resources will be applied at next stop |
| `DeviceStatus` | `resize_error` (18) | why resources aren't (fully) applied |
| `DeviceStatus` | `token_rejected_artifacts` (19) | transfers on hold waiting for a fresh token |
