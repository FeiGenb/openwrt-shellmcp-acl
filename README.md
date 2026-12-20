# openwrt-shellmcp-acl

Shared ACL rule files for [openwrt-shellmcp](https://github.com/FeiGenb/openwrt-shellmcp).

Layout (mirrors `/usr/share/mcp/acl` on the device):

- `core/` — safety floor (`00-deny-dangerous.acl` etc.). Installed by the
  `mcp-hints-core` package via git submodule. Users and AI clients cannot edit
  these from LuCI; only the operator can replace the package.
- Additional rule libraries can be synced onto devices under
  `/usr/share/mcp/acl/auto/<library>/` with `mcp-sync` (see the main repo).
  Reference order is controlled by `/usr/share/mcp/acl/auto/libraries.conf`
  (`primary <lib>` / `fallback <lib>`).

Each `.acl` file has one rule per line:

    <read|write|deny> <object-glob> <method-glob> [confirm] [# rationale]

See the main repository's `README.md` and `docs/DESIGN.md` for the full rule
format and security model.

## Package-aware sync

The root `requires.conf` maps file patterns to software packages:

    <path-glob> <package> [package ...]

When `mcp-sync` downloads this repository, a file matching a line is kept only
if **all** listed packages are installed on the device (detected from the apk
or opkg database). Files not listed in `requires.conf` are generic and always
synced. `requires.conf` itself is not installed into `/usr/share/mcp`.

Currently `core/60-airoha-npu-read.acl` requires `luci-app-airoha-npu`.
