# Licenses

## shelfkeeper

shelfkeeper's own code is under the **MIT license**: you can use, change and share it, including in other projects, as long as the copyright and license notice stay with it. See [LICENSE](https://github.com/fa11en82/shelfkeeper/blob/main/LICENSE).

## Third-party licenses

shelfkeeper uses these libraries, each under its own license. They aren't part of the repository; the Docker image includes them.

| Library | Used for | License |
|---|---|---|
| [requests](https://github.com/psf/requests) | talking to ABS, download clients, Audible, Hardcover, Open Library | Apache-2.0 |
| [PyYAML](https://github.com/yaml/pyyaml) | reading `config.yml` | MIT |
| [Pillow](https://github.com/python-pillow/Pillow) | drawing overlays on covers | MIT-CMU |
| [Flask](https://github.com/pallets/flask) | the web UI | BSD-3-Clause |
| [waitress](https://github.com/Pylons/waitress) | serving the web UI | ZPL-2.1 |
| [mutagen](https://github.com/quodlibet/mutagen) | reading audio tags during [intake](Intake) | **GPL-2.0-or-later** |
| [DejaVu fonts](https://dejavu-fonts.github.io/) | overlay text (in the image) | Bitstream Vera / free |

**The Docker image includes mutagen, which is licensed under GPL-2.0-or-later.** Its source and license text are in the image (`/usr/local/lib/python3.12/site-packages/mutagen` and its `COPYING` file) and at the link above. shelfkeeper's own code stays MIT. The image also contains Python and Debian packages, each under its own license.

### What that means in practice

- **Running shelfkeeper**, at home or anywhere, puts no conditions on you.
- **Reusing shelfkeeper's code** in your own project: keep the MIT notice. If your project also ships mutagen (as the image does), mutagen's GPL applies to that combined program when you distribute it: its source has to be available to the people you give it to.
