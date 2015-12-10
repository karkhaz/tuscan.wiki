# Corpus-based toolchain comparison: Design Document

We intend to investigate the viability of compiling thousands of
software packages with one or more alternative toolchains (C library &
compiler).

## Background & Overview

When providing an SDK to developers, one must decide on what toolchains
the SDK supports. It is important to consider the pros and cons of each
toolchain, but there is a lack of empirical data to help with making
this decision (but see for example [this comparison][libc-compare]).
This is especially important when the SDK targets legacy code (for
example, if we wish to port legacy code to NaCl); much
currently-existing code makes non-portable assumptions about the choice
of compiler and C library.

We wish to experimentally determine the issues that most commonly arise
from using various toolchains to compile various software under various
configurations. The factors that we shall vary across builds are:

* C library + compiler
    * [GNU C library][glibc]
    * [Bionic][bionic]
    * [musl][musl]
    * [Newlib][newlib]
    * [uClibc][uclibc]
    * [diet libc][diet-libc]
* Cross-compilation
    * Compiling for `{x86,ARM}_{32,64}`
* Cross-platform
* Static vs. dynamic linking

[libc-compare]: http://www.etalabs.net/compare_libcs.html
[glibc]: http://www.gnu.org/software/libc/
[bionic]: https://github.com/android/platform_bionic
[musl]: http://www.musl-libc.org/
[newlib]: https://sourceware.org/newlib/
[uclibc]: http://www.uclibc.org/
[diet-libc]: http://www.fefe.de/dietlibc/

## Experimental Set-Up

We shall attempt to build all software on [Arch Linux][arch] under the
various configurations described above. Arch provides over [7,500
software][arch-packages] packages in its official repositories, all of
which can be built from source using the [Arch Build System (ABS)][abs].

[arch]: https://archlinux.org/
[arch-packages]: https://www.archlinux.org/packages/
[abs]: https://wiki.archlinux.org/index.php/Arch_Build_System

### Arch Linux container

Our stages run in containers based on a standard Arch Linux image. The
container is augmented by the provision of several data-only containers,
which are mounted on the following directories:

* /sources: this directory contains the sources for all Arch Linux
  packages. Each source directory is obtained by running `makepkg
  --nobuild` in a directory in the ABS. (To build a package later, one
  can copy a source package directory from under /sources and run
  `makepkg --noextract)`. This directory is kept around between builds,
  and there should never be a need to repopulate it.

* /tuscan_data: this directory holds data that is shared between stages.
  Stages can write data to a shared location by using the
  `OutputDirectory` class in `tuscan/utilities.py`.

* /mirror: this is a mirror of all Arch Linux x86_64 repositories. There
  should be no need to download packages from remote mirrors;

* /package_repo: a repository of packages that we have built with the
  toolchain. The actual container mounted at this directory depends
  on what toolchain we are building with. For each toolchain, packages
  built with that toolchain are added to the repository, and can be
  installed from that repository later if the build of another package
  depends on it.


### Package build order & toolchain considerations

For this discussion, let us assume that we have the following packages:

* bar, which provides:
    * a binary to be installed as `/usr/bin/bar.exe`
    * a shared library to be installed as `/usr/lib/libbar.so`
* foo, which has a makedependency on bar.

Arch Linux does not distinguish between two kinds of makedependency. foo
might makedepend on bar because:

* The build process of foo needs to run `bar.exe`; and/or
* the build process of foo needs to link against `libbar.so`.

Which of these two fact is true has implications on the build order of
foo w.r.t. bar, and what files need to be installed, when performing a
toolchain build of foo.

* If foo needs to run `bar.exe`, then the official (glibc/gcc) version
  of `bar.exe` must be installed in `/usr/bin` before attempting to
  build foo. It must be the official one rather than a toolchain build,
  as the binary will not run if it was built for a different
  architecture.

* If foo needs to link against libbar, then the _toolchain_ build of
  `libbar.so` must be installed. It must be a toolchain build, since a
  toolchain build of foo cannot link against an official build of
  libbar.  `libbar.so` cannot be installed in a standard location (i.e.
  `/usr/lib`), since other binaries that need libbar while running will
  fail to load libbar if it is a toolchain build. Thus, libbar.so must
  be installed in a nonstandard location (e.g.
  `/toolchain_repo/usr/lib`) and the compiler for foo must be instructed
  to use `/toolchain_repo` as a sysroot. All this implies that the
  toolchain build of bar must happen before the toolchain build of foo.


### Filesystem

The above discussion informs the following mandates for the filesystem
of our build containers:

* There shall be only one directory for binaries--`/usr/bin`---and this
  shall only contain binaries from official Arch packages. There is no
  need to keep binaries from toolchain builds, since we never run
  these---so they may be discarded after being built.
* There shall be two directory roots for shared libraries.
  * The default location---`/usr/lib`---shall contain libraries from
    official Arch packages.
  * A nonstandard location---`/toolchain_repo/usr/lib`---shall contain
    shared libraries from the toolchain build (and similar for
    `/usr/include`). `/toolchain_repo` itself shall be a data container
    mounted at that location. Toolchain builds shall be instructed to
    link against libraries and headers under that directory using `-I`
    and `-L`.


### Packaging

Arch packages are simply tarballs containing files to install in a
hierarchy that mirrors that of the installation location. (This isn’t
totally correct, see below). Thus, `bar.pkg.tar.xz` will contain
`/usr/{bin/bar.exe,lib/libbar.so}` in the archive. We propose that, upon
a successful toolchain build of `bar.pkg.tar.xz`, we shall perform the
following operations on that archive:

* Move the toolchain-built shared libraries (under `/usr/lib` in the
  archive) to their nonstandard location (in the archive);
* Add the official Arch shared libraries for bar to the `/usr/lib`
  directory in the archive;
* Discard the toolchain-built binary from `/usr/bin` in the archive;
* Add the official Arch binary for bar to the `/usr/bin` directory in
  the archive.

Thus, from a toolchain-built package that looks like this:

    bar.pkg.tar.xz
    \_ usr
        \_ lib
        |   \_ libbar.so   # Toolchain-built shared library
        \_ bin
            \_ bar.exe     # Toolchain-built binary

we end up with a ‘hybrid package’ like this:

    bar.pkg.tar.xz
    \_ usr
    |   \_ lib
    |   |   \_ libbar.so   # Official Arch shared library
    |   \_ bin
    |       \_ bar.exe     # Official Arch binary
    \_ toolchain_repo
        \_ usr
            \_ lib
               \_ libbar.so # Toolchain-built shared library

This means that, when trying to build foo, we notice that bar is a
makedependency and install its ‘hybrid package’; this takes care of both
the case where foo needs to run `bar.exe`, and the case where foo needs
to link against `libbar.so`.


### Skipping builds of ‘tools’

Some packages only ever get run, and never linked against; we call these
packages ‘tools’. There is no need to make a toolchain build of tools,
since we only care about their binaries, and the binaries need to be
native anyway (in order to run). Not building tools has the nice
advantage of avoiding many circular dependencies---many tools depend on
each other to build, e.g. doxygen has a circular dependency with cmake.

### Arch depiction of dependencies & build order
Arch PKGBUILDs describe two kinds of dependency relationships, as
specified in the [man][pkgbuild-man]:

* depends---packages that this package depends on to run
* makedepends---packages that this package depends on to build but which
  are not needed at runtime.

Note that packages that are needed both at build and run-time are
specified as `depends` and not as `makedepends`. This implies that, when
considering build order, we must build packages in both the `depends`
and `makedepends` arrays of a package before building the package
itself.


### Package creation

After creating a hybrid package, the final metadata needs to be
generated in order for the resulting tarball to be a true Arch Linux
package. [This page][creating-packs] notes that several dot-files are
present in Arch Linux packages. The `.PKGINFO` file is not
toolchain-specific, and thus can be copied from the vanilla or toolchain
package into the hybrid package. However, the `.MTREE` file contains
hashes and other data about the files package, and pacman will refuse to
install a package if the `.MTREE` is malformed.

For posterity, here is the procedure for creating a package once all the
files (vanilla and toolchain) are in place (including the `.PKGINFO`).

1. cd into the top-level directory where package files are
1. Generate a .MTREE file:

        bsdtar -czf .MTREE --format=mtree --options=’!all,use-set,type,uid,gid,mode,time,size,md5,sha256,link’ * .*

1. Tar up all the files:

        bsdtar -cf - * .* | xz -c -z > pkg_name.pkg.tar.xz

1. Check that you have the directory structure correct---this command
   should return 0:

        bsdtar -tqf pkg_name.pkg.tar.xz .PKGINFO >/dev/null 2>&1

1. Add the package to one of the local repositories, ready to be
   installed for future builds.

        repo-add /package_repo/tuscan.db.tar.xz pkg_name.pkg.tar.xz

   (Information from [here][mtree-thread] and reading the Arch Linux
   scripts repo-add and makepkg).

[pkgbuild-man]: https://www.archlinux.org/pacman/PKGBUILD.5.html
[creating-packs]: https://wiki.archlinux.org/index.php/Creating_packages
[mtree-thread]: https://lists.archlinux.org/pipermail/arch-general/2015-April/039015.html
