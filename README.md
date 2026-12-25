# SPOOLES 2.2

SPOOLES solves large systems of linear equations. CalculiX uses it. This is a copy of the original release with two small corrections beside it; it is not a project of our own.

| Folder | What it is |
|---|---|
| `spooles-2.2/` | The contents of the original archive, unchanged |
| `patches/1-calculix-large-models.patch` | The correction that the author of CalculiX offers for large models |
| `patches/2-is1-windows.patch` | Our addition to it, for Windows |

## Origin

| File | Address | SHA-256 |
|---|---|---|
| `spooles.2.2.tgz` | https://www.netlib.org/linalg/spooles/spooles.2.2.tgz | `a84559a0e987a1e423055ef4fdf3035d55b65bbe4bf915efaa1a35bef7f8c5dd` |
| `ccx_2.24.SPOOLEScorrection.tar.bz2` | http://www.dhondt.de/ccx_2.24.SPOOLEScorrection.tar.bz2 | `be2ab25972ae95264ff6ab7fd16d7122179cfb867dc373f41bb1d63b98688b00` |

The checksums are of the files we downloaded in December 2026. Neither site publishes any.

## What the corrections change

Both change one file, `I2Ohash/src/util.c`. Two numbers are multiplied there to find a place in a table. In large models the product doesn't fit into 32 bits.

1. The first patch calculates it with `long int`, which has 64 bits on Linux. CalculiX's author offers the changed file; the patch is the difference to the original.
2. On Windows `long int` has only 32 bits. The second patch makes it `long long`, which has 64 bits on both.

To apply them:

    cd spooles-2.2
    patch -p1 < ../patches/1-calculix-large-models.patch
    patch -p1 < ../patches/2-is1-windows.patch

## Terms

- SPOOLES: "This release is entirely within the public domain; there are no licensing restrictions, and there is no warranty of any sort." (`spooles-2.2/spooles.2.2.html`)
- First patch: its archive contains no terms of its own. It is offered on the page of CalculiX, which is under the GNU General Public License, version 2.
- Second patch: one changed word on top of the first patch.

SPOOLES was written at Boeing Phantom Works by Cleve Ashcraft, Roger Grimes, Dan Pierce, Yichi Pierce and David Wah (`spooles-2.2/spooles.2.2.html`).
