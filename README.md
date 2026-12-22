# Monster Reads packs

Study packs for the Monster Reads app. The app downloads them when you ask for one; you don't need to download anything here yourself.

| Pack | What is in it | Size | Licence |
| --- | --- | --- | --- |
| [3D anatomy: skeleton](https://github.com/danishamar568/monster-reads-packs/releases/tag/anatomy-skeleton-1) | 205 bones and 36 cartilages to turn, zoom, name and hide | 4.0 MB | CC BY 4.0 |

For learning, not for diagnosis.

## Where the 3D models come from

BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International.

- Source: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html
- Licence: https://creativecommons.org/licenses/by/4.0/
- Changes: the meshes were converted from OBJ to a compact binary form (positions rounded to 1/65536 of the model's size) and turned Y-up; parts were grouped into body regions. Names are unchanged.

## How the app checks a pack

Each version of the app holds the SHA-256 of every manifest it offers, and each manifest holds the SHA-256 and the size of its files. A file that doesn't match is not used.
