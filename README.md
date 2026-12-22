# Monster Reads packs

Study packs for the Monster Reads app. The app downloads them when you ask for one; you don't need to download anything here yourself.

| Pack | What is in it | Size | Licence |
| --- | --- | --- | --- |
| [3D body: bones](anatomy-skeleton-2) | 203 bones and 37 cartilages | 1.3 MB | CC BY 4.0 |
| [3D body: muscles](anatomy-muscles-1) | 398 muscles, 20 tendons and bands | 3.4 MB | CC BY 4.0 |
| [3D body: blood vessels](anatomy-vessels-1) | 640 arteries and veins | 2.2 MB | CC BY 4.0 |
| [3D body: organs](anatomy-organs-1) | heart, airways, gut, liver, kidneys, glands, teeth: 183 parts | 1.2 MB | CC BY 4.0 |
| [3D body: brain and eyes](anatomy-nerves-1) | 163 parts | 1.3 MB | CC BY 4.0 |

For learning, not for diagnosis.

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

## How the app checks a pack

Each version of the app holds the SHA-256 of every manifest it offers, and each manifest holds the SHA-256 and the size of its files. A file that doesn't match is not used.
