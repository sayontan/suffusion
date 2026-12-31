![Release](https://img.shields.io/github/v/release/sayontan/suffusion)
![License](https://img.shields.io/github/license/sayontan/suffusion)

# Suffusion

The Suffusion Theme for WordPress used to be distributed from the official WordPress site at `https://wordpress.org/themes/suffusion`. However, it was pulled from the repository in June 2016. This site is intended to serve as the source for the last working version of the code. Note that the author (@sayontan) no longer maintains or offers support for the theme, and the code has been made available at the behest of its users.

## Installation

To install the theme:

1. Download the latest version from the [`dist`](https://github.com/sayontan/suffusion/tree/master/dist) folder of this repository
2. Unzip the contents to your `wp-content/themes` folder of your WordPress installation
3. Activate the theme from your WordPress dashboard, under Appearance &rarr; Themes

<<<<<<< Updated upstream
=======
## Preparing a release

Run the **Prepare release** workflow manually on the `master` branch of `sayontan/suffusion`. It packages `code` as `dist/suffusion.<version>.zip`, using the version in `code/style.css`, and creates or updates a pull request from the `release` branch to `master`. The workflow merges the pull request immediately if permitted, or enables auto-merge until the requirements are met. After an immediate merge, it creates a draft GitHub release with a `v<version>` tag and generated notes. If the merge is delayed, the draft must be created separately. The workflow waits up to 350 minutes for the merge before deleting the unchanged `release` branch; if it times out, delete the branch separately after the merge. The repository's Actions settings must allow GitHub Actions to create pull requests, and auto-merge must be enabled if requirements delay the merge.

>>>>>>> Stashed changes
## Old Versions

The last version officially released through WordPress was 4.4.9. The ZIP file corresponding to it and other old versions have been made available in the [Suffusion Archive](https://github.com/mbtools/suffusion-archive).

## License

This program is distributed under the terms of the GNU General Public License (GPL) v3 (or newer). You are free to use, modify, redistribute, and sell it under the terms of GPL v3, the primary among which is the retention of the GPL license for the distributed code.

## Warranty

This program is distributed in the hope that it will be useful, but without any warranty; without even the implied warranty of merchantability or fitness for a particular purpose.

## Support

The author has stopped making modifications to the theme and no longer supports the theme actively, but a few collaborators have continued to keep the theme up to date. The original support forum on `https://aquoid.com/forum` was shut down with effect from February 2019, and support will henceforth be provided via this GitHub repository by other volunteers. 

Feel free to open an issue or create pull requests! 

