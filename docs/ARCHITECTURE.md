# `terraform-hetzner-volume` Architecture

One call manages one volume at a fixed Terraform address. Its optional attachment has a separate address,
so detaching the volume leaves the storage in place.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource                   | Where | Purpose                                                                   |
| -------------------------- | ----- | ------------------------------------------------------------------------- |
| `hcloud_volume`            | Root  | Create storage in a location, optionally with an initial filesystem.      |
| `hcloud_volume_attachment` | Root  | Connect the volume to a server and request automatic mounting if enabled. |

### Left out

- The volume's inline `server_id` and `automount` settings would duplicate attachment ownership. Only the attachment manages them.
- Filesystem growth after a resize belongs to the guest operating system. The volume resource sets the size of the underlying storage.
