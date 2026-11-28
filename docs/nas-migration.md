# NAS migration

Status: deployed on 2026-11-28. All 56 transferred files passed SHA-256 checks
before startup (286,945,875 bytes). The container runs as 568:568, is healthy,
and all four saved headless slots reconnected. HTTP and HTTPS health checks
passed. Local development startup was verified with no account configured and
no character processes.

## Deployment

Use `distribution/compose.nas.yaml`, installed as
`/mnt/Main/stacks/party-console/compose.yaml`, with a server-side `.env` if
additional secrets are needed. Persistent data belongs in the ZFS dataset
`Main/App_Storage/adventureland`, mounted from its new `data` subdirectory to `/data`.
Stack and dataset ownership is 568:568 with no access for other users.

The existing dataset contains an obsolete `party-data` directory (about 145 KB)
from a failed deployment and an existing snapshot. The operator explicitly
authorized deleting its old contents. Snapshot before clearing the dataset's
files and creating the new `data` directory. Do not import or merge the obsolete
contents. Read-only inspection found no matching Docker container or
adventureland Compose file.

Publish the current fork through GitHub Actions to
`ghcr.io/guptafox/adventureland-party-console:latest` before deployment. That
publication uses `.github/workflows/nas-image.yml` on the organization's
`deploy/nas` branch. The `nas` Dockerfile target makes the application runtime
writable by UID 568: startup writes `.caracal/config.js`, and the stock image
owns `/app` as UID 1000. CI verifies startup with UID 568 and temporary data
before publishing. The ordinary release target is unchanged.

Dashboard: `http://10.5.1.217:31011`; client HTTPS: port 31012. No LAN
domain or SSO change is included. Verify both ports are still free immediately
before deployment. Use Watchtower for image updates; the app's Docker updater
and Docker socket mount are unnecessary for this deployment.

## Full data transfer

The source installation is `/home/thefonze7/Projects/adventureland-party-console`.
Its former production state has been moved to a private local backup. This T3
worktree contains source code but does not contain the live data.

1. Prepare and validate the published image and stack while the local bot runs.
2. Stop the native hosting launcher gracefully and verify its coordinator and
   character processes have exited. Do not start the destination before this.
3. Make a private local backup of `.build/hosting-data` and the real
   `.caracal/localStorage`, `.caracal/game_files`, and `.caracal/logs`
   directories. Keep the original installation and this backup for rollback.
4. Stage the contents of `.build/hosting-data` as the destination data root.
   Overlay the contents of the three real `.caracal` directories onto the
   corresponding destination subdirectories. They are real directories in this
   installation, rather than links into hosting-data; the hosting-data copies
   are empty. Preserve credentials, TLS material, metrics, import backups, and
   all other persisted files. Never print their contents or commit the archive.
5. Transfer over SSH. Compare a relative-path SHA-256 manifest of every staged
   file against the destination before startup. Apply NAS ownership and modes.
   Snapshot the populated dataset before first launch. If the destination
   already exists, snapshot it before changing any of its data.
6. Runtime process locks are not portable state. Retain them in the backup;
   omit stale writer lock files from the destination only after confirming
   shutdown. Let the destination create its own runtime locks. TLS runtime
   configuration is regenerated for the new paths at startup.
7. Start the service and verify container health, mounted storage, account
   recognition, saved character configuration, character connections, metrics,
   and dashboard responses. Check logs for storage and permission failures
   without exposing credentials. Files can change after startup, so checksum
   comparison must happen before it.
8. Refresh home-network inventory and document the deployed service there.

This copies persisted application state, including credentials that the import
feature deliberately excludes. Browser storage belongs to the browser, and
live connections/process memory must be recreated. Clients using the old
machine's loader URL need the destination URL.

## Development and rollback

The original source checkout now has fresh, separate data directories and no
production credentials or character state. Start development with
`./scripts/start-console.sh`; the startup check was stopped after verification.
Do not reconnect it to production credentials or reuse the production character
roster. This clean T3 worktree is also suitable for separate development.

The private backup is under `~/.local/share/adventureland-migration/20261128-123629`.
It includes a complete archive, original directories under `source-original`,
the staged data, and the checksum manifest. Keep it private; it contains account
credentials and TLS keys. The original checkout's
`.build/hosting-data/MIGRATED.txt` records the backup location.

For rollback, stop the NAS service and confirm its character processes have
exited. Move the fresh local development directories aside, then restore the
original paths from `source-original` before restarting the local launcher.
Never run both against the production characters. Do not delete the NAS dataset
or the local backup.
