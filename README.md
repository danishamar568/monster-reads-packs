# Monster Reads packs

Study packs for the Monster Reads app. The app downloads them when you ask for one; you don't need to download anything here yourself.

| Pack | What is in it | Size | Licence |
| --- | --- | --- | --- |
| [3D body: bones](anatomy-skeleton-2) | 203 bones and 37 cartilages | 1.3 MB | CC BY 4.0 |
| [3D body: muscles](anatomy-muscles-1) | 398 muscles, 20 tendons and bands | 3.4 MB | CC BY 4.0 |
| [3D body: blood vessels](anatomy-vessels-1) | 640 arteries and veins | 2.2 MB | CC BY 4.0 |
| [3D body: organs](anatomy-organs-1) | heart, airways, gut, liver, kidneys, glands, teeth: 183 parts | 1.2 MB | CC BY 4.0 |
| [3D body: brain and eyes](anatomy-nerves-1) | 163 parts | 1.3 MB | CC BY 4.0 |
| [Guide: Python](guide-python-1) | Python 3.14: the language, its library, the tutorial, how-tos and questions | 2.6 MB | PSF License; code examples also 0BSD |
| [Guide: NumPy, pandas, Matplotlib](guide-data-1) | 2,000 functions with examples, from their own docstrings | 1.1 MB | BSD-3-Clause; Matplotlib licence |
| [Guide: JavaScript](guide-javascript-1) | the language and a course, from MDN | 1.3 MB | CC BY-SA 2.5; code samples CC0 |
| [Guide: HTML and CSS](guide-web-1) | every element and property, from MDN | 2.3 MB | CC BY-SA 2.5; code samples CC0 |
| [Guide: Commands](guide-commands-1) | 7,600 commands by example, from tldr pages | 1.4 MB | CC BY 4.0 |
| [Guide: C and C++](guide-cpp-1) | The C++ library by example, C++ since 2011, the C library and Linux calls: 520 pages | 0.7 MB | CC BY 4.0 (own pages), MIT, the notices of the Linux man-pages |
| [C++](tool-cpp-1) | a real C and C++ compiler that runs on the phone, without internet | 40 MB | Apache-2.0 WITH LLVM-exception; MIT and others for the C library |
| [R](tool-r-1) | R 4.6 itself, with its plots, data and help pages | 43 MB | GPL-2.0-or-later; LGPL-2.1 and others for its libraries |
| [Packages for R](tool-rmore-1) | 128 packages: ggplot2, dplyr and the tidyverse, MASS, survival, lme4, caret, car … | 94 MB | each its own: MIT, GPL-2, GPL-3, Apache-2.0 and others |
| [PostgreSQL](tool-postgres-1) | the PostgreSQL 19 database itself | 16 MB | PostgreSQL Licence; Apache-2.0 |
| [PHP](tool-php-1) | PHP 8.4 with SQLite and text functions | 8 MB | PHP License 3.01; Apache-2.0 |
| [Ruby](tool-ruby-1) | Ruby 3.4 with its standard library | 9 MB | Ruby Licence or BSD-2-Clause; MIT |
| [Linux](tool-linux-1) | a small, whole Linux (Alpine 3.22) with a shell, editors, git and manual pages | 38 MB | GPL-2.0, GPL-3.0, MIT, BSD and others |

For learning, not for diagnosis.

The languages, the database and Linux were made by others; each folder has a `licences.txt` that names every part, its licence in full and where its source is.

## Where the 3D models come from

BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International.

- Source: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html (version 4.0)
- Licence: https://creativecommons.org/licenses/by/4.0/

Changes made for the app:

- The meshes were thinned to fewer triangles, rounded to 0.1 mm (0.05 mm for the brain and eyes), stored in a compact form and turned Y-up.
- Files that are pieces of one named structure were joined.
- Parts were grouped by body region, tissue and depth. The depth (what covers what) was worked out from the shapes.
- The left and the right of four pairs were the wrong way round in the source and were put right: ascending lumbar vein, brachium of superior colliculus, flexor pollicis brevis, middle pharyngeal constrictor.
- Skin, hair, the outer ear, the lips and the blood spaces inside the heart were left out.
- All other names are unchanged.

BodyParts3D 4.0 doesn't have every structure. Missing, for example: latissimus dorsi, the inner belly muscles, the muscles of the face and of chewing, the outside of the lungs, the thyroid, the spinal cord and most nerves.

## Where the guides come from

Each guide is reduced to plain text, tables and code and packed so that one page can be read without the rest. The full licence, and who wrote it, stand on the last page of each guide.

- **Python**: Python’s own documentation, © 2001 Python Software Foundation. Made from the sources of Python 3.14.2 (https://github.com/python/cpython). Left out: the parts about C, installing and what’s new, and pictures. Licence: https://docs.python.org/3/license.html
- **NumPy, pandas, Matplotlib**: the docstrings of NumPy 2.4.6 (© NumPy Developers), pandas 3.0.2 (© AQR Capital Management, LLC, Lambda Foundry, Inc. and PyData Development Team, and open source contributors) and Matplotlib 3.10.8 (© Matplotlib Development Team). Their licences are in the guide in full.
- **JavaScript**, **HTML and CSS**: MDN Web Docs by Mozilla Contributors (https://github.com/mdn/content), CC BY-SA 2.5 (https://creativecommons.org/licenses/by-sa/2.5/). These two guides are shared under the same licence. Changes: live examples, browser tables, specifications and pictures are left out; some marks are said in words. Every page links to the page it comes from.
- **Commands**: tldr pages, © 2014 to today the tldr-pages team and contributors (https://github.com/tldr-pages/tldr), CC BY 4.0. Changes: laid out for the app; the long form of options is shown.

A guide is `guide.json.z` (its list of pages and names) and `chunk-N.z` (the pages), both raw deflate of JSON.

## Where the C++ compiler comes from

- **Clang, LLD, libc++, libc++abi, libunwind and compiler-rt** by the LLVM Project (https://llvm.org), version 22, built to WebAssembly by YoWASP (https://yowasp.org, npm package `@yowasp/clang` 22.0.0-git20695-13).
- **The C library**: wasi-libc (https://github.com/WebAssembly/wasi-libc), with musl and others inside.

Changes made for the app:

- libc++, libc++abi and libunwind were built again from the same LLVM sources, this time with exceptions, so that `throw` and `catch` work.
- Files that a small program never needs were left out.
- `<bits/stdc++.h>` was added, and the usual headers were read once in advance (`all.pch`).
- `start.o` is new. It says in plain words which exception nobody caught, and what clang's own checks found: a null pointer, a place outside an array, a number too large.

All licences stand in full in `tool-cpp-1/licences.txt`. The `.z` files are raw deflate.

## How the app checks a pack

Each version of the app holds the SHA-256 of every manifest it offers, and each manifest holds the SHA-256 and the size of its files. A file that doesn't match is not used.
