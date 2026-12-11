<!-- Draft body for the upstream PR from pr/recv-mount-protection to zrepl/zrepl.
     Title: feat(endpoint)!: keep received datasets unmounted by default -->

Receiving jobs (pull and sink) pass the send stream's properties to `zfs recv` unchanged, so the sending side decides whether and where received datasets are mounted, and whether received zvols get device nodes.

This change makes receives keep data unmounted by default:

- `zfs recv` runs with `-u`.
- Unless the user configured the property themselves, it overrides `mountpoint=none` and `canmount=off` for filesystems, `volmode=none` for zvols, and `org.openzfs.systemd:ignore=on` on Linux.
- `zfs recv` rejects `-o mountpoint` / `-o canmount` for a zvol, even in a `send -p` stream, so the receiver reads the first dataset's BEGIN record from the stream header to choose the right set.
- `recv.properties.mount_protection: false` restores the previous behavior.

**Breaking change:** received filesystems are no longer mounted, and received zvols get `volmode=none`, unless `mount_protection` is disabled. Documented in `docs/changelog.rst` and `docs/configuration/sendrecvoptions.rst`.

The other commits read the stream header before placeholder state is cleared, fix a test in `internal/zfs` (check excluded flags by value rather than slice index), and add a platform test showing that a `zfs send -R` stream is refused: zrepl always receives into a named snapshot, which `zfs recv` rejects for a multi-snapshot stream, so a child's own `mountpoint` never reaches the receiver.

### Testing

- Unit tests for config parsing, the property override logic and the stream header parser.
- New platform tests in `recvMountProtection.go` (filesystem, zvol, protection disabled, truncated header, recursive stream), run on Debian 13 (ZFS 2.3) and FreeBSD 15.1 (ZFS 2.4), along with the existing platform suite.
- Running in production on a fork since 2026-11-20.

This change was written with help from Claude (Anthropic's AI assistant); I reviewed and tested it.
