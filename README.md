# netboot.xyz Nix flake

A Nix flake that packages the boot files published by [netboot.xyz](https://netboot.xyz/) as [upstream GitHub releases](https://github.com/netbootxyz/netboot.xyz/releases).

## What it publishes

One package per asset listed in the pinned release's SHA-256 checksum manifest. Each package places that single upstream file in the store at `$out/<upstream filename>`, so these are paths to serve or copy, not programs to run.

```nix
# flake.nix
{
  inputs.netbootxyz.url = "github:jgus-org/netbootxyz-flake";

  # inputs.netbootxyz.packages.${system}.netboot-xyz-kpxe
  # inputs.netbootxyz.packages.${system}.netboot-xyz-efi
  # inputs.netbootxyz.packages.${system}.netboot-xyz-arm64-efi
}
```

Attribute names are the upstream filenames with `.` replaced by `-`. `nix flake show` lists the assets in the checksum manifest rather than every release asset. `packages.<system>.default` is `netboot-xyz-iso`, the `netboot.xyz.iso` image.

Which file a given boot path needs — an iPXE chainload (`netboot.xyz.kpxe`, `netboot.xyz-undionly.kpxe`, `netboot.xyz.efi`, `netboot.xyz-snponly.efi`), a mountable image (`.iso`, `.img`), or one of the arm64, `metal` or Secure Boot variants — is covered by upstream's [documentation](https://netboot.xyz/docs/). The flake passes these files through unchanged.

## Runtime assumptions

The Nix build does not execute these files. Firmware on the booting machine executes the iPXE/EFI bootloaders. A consumer serves `$out/<file>` over TFTP or HTTP for a PXE or UEFI boot path, or writes an `.iso`/`.img` to media. Outputs are defined for `x86_64-linux`, `aarch64-linux` and `aarch64-darwin`.

See [LICENSE.md](LICENSE.md) for licensing and copyright, and [NOTICE.md](NOTICE.md) for the terms of upstream and distributed artifacts.
