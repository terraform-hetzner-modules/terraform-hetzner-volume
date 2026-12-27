# Upgrading `terraform-hetzner-volume`

This module requires Terraform or OpenTofu `>= 1.7` and `hetznercloud/hcloud ~> 1.70`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep the volume in its current location. Changing the location can replace it.

The upgrade steps have not been tested in a live Hetzner project.

## From v1 to v2

| v1                                 | v2                                                                                     |
| ---------------------------------- | -------------------------------------------------------------------------------------- |
| Engine `>= 1.0`                    | `>= 1.7`                                                                               |
| `hetznercloud/hcloud ~> 1.49`      | `hetznercloud/hcloud ~> 1.70`                                                          |
| Known non-null `server_id`         | Attachment remains automatic.                                                          |
| `server_id` unknown until apply    | Set `attach = true` so Terraform knows the attachment count at plan time.              |
| Omitted or null `server_id`        | Leave `attach` unset to create an unattached volume. v1 always declared an attachment. |
| `hcloud_volume_attachment.current` | `hcloud_volume_attachment.current[0]` via the included `moved` block.                  |

The volume keeps its address, `hcloud_volume.current`. Keep the `moved` block in any downstream copy.
With the same server and volume, expect the attachment address to move without any change to the resources.
Stop if the plan replaces the volume or detaches an attachment you intend to keep.

Check consumers of `volume_attachment_id` and `volume_attachment_server_id`. Both return null without an
attachment. The new `volume` and nullable `attachment` outputs expose the complete provider objects.
Review the new `labels` input and set any existing labels you want to retain.
