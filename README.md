# darling-IOKitTools

## Upstream URL

https://github.com/apple-oss-distributions/IOKitTools/tree/IOKitTools-125

The tree is Apple's `IOKitTools` at Apple's newest release, `IOKitTools-125` (2024-09-24).
`darling-IOKitTools` is `src/external/IOKitTools` in `darlinghq/darling`, and the
superproject builds the three tools through the `CMakeLists.txt` in this repository
(`add_subdirectory(external/IOKitTools)`; `ioreg`, `ioclasscount` and `ioalloccount` are
installed into `libexec/darling/usr/sbin`).

`IOKitTools-114.40.1` was the revision this tree used to carry;
`IOKitTools-114.40.1` -> `IOKitTools-125` is Apple's whole delta (5 files):
`ioclasscount.tproj/ioclasscount.c` is rewritten (+292/-200), `ioreg.tproj/ioreg.c` gains the
`-y` ("no user classes") option (+67/-25, with `ioreg.tproj/ioreg.8`),
`ioalloccount.tproj/ioalloccount.c` one line, and the Xcode project.

`CMakeLists.txt` and this README are Darling's own; everything else is Apple's, except for the
`kIOUserClassesKey` fallback in `ioreg.tproj/ioreg.c`: `ioreg -y` looks the `IOUserClasses`
property up, and the key is defined in the SDK's `IOKit/IOKitKeys.h`, which neither Darling's
headers nor `darling-iokituser` has, so the update adds

    #if defined(DARLING) && !defined(kIOUserClassesKey)
    #define kIOUserClassesKey "IOUserClasses"
    #endif

to that file.  The property does not exist in the guest, so the option lists nothing.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
