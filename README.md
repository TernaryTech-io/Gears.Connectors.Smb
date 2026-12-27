# Gears.Connectors.Smb

Use Windows shares, NAS boxes and Samba servers as connected storage in Gears.

This is the SMB connector for Gears, a self-hosted low-code builder for data-driven applications.
It ships with Gears, so there's nothing to install.

> Early and actively evolving, so it may change. It targets `net10.0`.

## What it adds

- **Storage:** a folder on a share. Nothing is mounted, so it works the same on Windows, on Linux and in containers.
- **Pickers:** choose shares and folders from a list.

## Credentials

Add one to the project's Vault:

| Credential | Description |
| --- | --- |
| **SMB account** | An account on a Windows share, a NAS or a Samba server, with the server it's for. |

## Building from source

```bash
dotnet build
dotnet test --project tests/Gears.Connectors.Smb.Tests
```

Some tests start a server in Docker, and are skipped without it.

It's built on [Gears.Core](https://github.com/TernaryTech-io/Gears.Core), at the version `GearsCoreVersion` sets in
`Directory.Packages.props`. It uses [SMBLibrary](https://github.com/TalAloni/SMBLibrary).

## License

[Mozilla Public License 2.0](https://github.com/TernaryTech-io/Gears.Connectors.Smb/blob/main/LICENSE). Dependencies keep their own licenses. In particular,
SMBLibrary is LGPL-3.0-or-later.
