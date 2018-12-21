# Skyline Tools

This is a package of useful utilities and distributions to use with skyline models in BEAST2. For now the package only supports the birth-death skyline (BDSKY) and multitype birth-death process (BDMM), but there is no reason these utilities cannot be used by other models.

## Package contents

- [TreeSlicer](TreeSlicer)
- Ornstein-Uhlenbeck smoothing prior

## Installation

To install Skyline Tools:

1. Download and install [BEAST2](www.beast2.org).
2. Launch the BEAUti application distributed with BEAST.
3. From the File menu select "Manage Packages".
4. Click the "Package repositories" button at the bottom of the Package Manager dialog box.
5. Select "Add URL" and enter the following URL: `https://laduplessis.github.io/skylinetools/package.xml`.
7. Click the "Done" button, then select "skylinetools" from the list of packages.
8. Click the "Install/Upgrade" button. Once installation is complete, XML files using SkylineTools can be run from BEAST2.


## Citation

If you use TreeSlicer in any of your XML files please add a link to this repository.

## License

This package is distributed under the GNU General Public Licence version 3, which is contained in this directory in the file named COPYING.
