# idea

A phone-friendly place to keep art ideas, in a single file, `index.html`. Each idea can have formatted notes, a fandom, characters, relationships, additional tags, links, pictures and named connections to other ideas, shown as a wall of cards or a map.

Everything is saved in the owner's OneDrive, under `Code/Idea`:

- `ideas.xlsx` holds the ideas (sheet `Ideas`) and their connections (sheet `Relationships`). The sheet `Saved values` remembers every fandom, character, relationship and additional tag, one column each, for reuse. Rows can be edited in Excel; keep the sheet and column names.
- `images/` holds the pictures and drawings. Large photos are shrunk to about 2000 pixels.

If the folder or workbook is missing, the app creates it.

## Setup

1. Host `index.html` on GitHub Pages: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
2. In the Azure portal, open the app registration and, under Authentication, add `https://surfacage.github.io/idea/` (with the final slash) as a **Single-page application** redirect.
3. Make sure the registration accepts personal Microsoft accounts, which is the only kind the app signs in.
4. Open the page, sign in and allow access to your files.

## Settings

Near the top of the app's main script:

- `CLIENT_ID`: the application ID. It is a public identifier, not a secret.
- `FOLDER`, `BOOK`, `PICS`: where files are kept in OneDrive.
- `OWNER`: one-way codes for the only account that may sign in, so that no email address appears in public code. An empty list lets anyone in, each with their own OneDrive.

The lock runs in the browser, so it keeps other people out of this page rather than protecting the data. The data is protected by the Microsoft sign-in: the app only ever reaches the OneDrive of whoever signed in.

Includes [JSZip](https://stuk.github.io/jszip/) 3.10.1, used under the MIT license.
