# Open World Repo: texts of East Asia

The texts of [Open World Repo](https://openworldrepo.com) that come from East Asia, stored byte for byte as their archives have them. Titles, authors, identifiers, licences and checksums are in the catalog, [openworldrepo/openworldrepo](https://github.com/openworldrepo/openworldrepo).

| Folder | Archive | Texts | Licence |
| :--- | :--- | :--- | :--- |
| `text/kanripo/` | [Kanripo](https://www.kanripo.org): Chinese literature in the classical language, from the Siku quanshu, the Sibu congkan and the Daoist canon | 5,021 editions, 2.4 GB | CC BY-SA 4.0 |

The 134 texts of Kanripo that joined the catalog first are in the main repository.

## Find and read a text

A text has the number of its archive: `KR2k0025` is in `text/kanripo/KR2k/KR2k0025/`, a file for each scroll. The catalog tells which work that is. The simplest way to read one is the [owrep](https://openworldrepo.com/app/) app or its command line:

```text
owr search "huang zongxi"
owr show 11638
```

The files are plain text in the Mandoku format of the archive: `<pb:...>` marks a page of the old print, `¶` the end of a line, and small notes stand in brackets as `(first column/second column)`.

To take a few texts without downloading all of them:

```text
git clone --filter=blob:none --sparse https://github.com/openworldrepo/text-east-asia
cd text-east-asia
git sparse-checkout set text/kanripo/KR2k/KR2k0025
```

There is a full copy of this repository on [Hugging Face](https://huggingface.co/datasets/openworldrepo/text-east-asia).

## How the texts get here

A release reads the catalog of the version in `CATALOG_VERSION`, copies every text that is not here yet from its archive, and checks its size and SHA-256 against the catalog. A text never changes under its name.

Please report mistakes in a text to its archive, and mistakes in a title, author or date to [the catalog](https://github.com/openworldrepo/openworldrepo/issues).

## Licence

The texts are under the licence that their archive states, given for every edition in the catalog. The texts of Kanripo are under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); please name the Kanseki Repository when you use them.

This is an independent project. It is not affiliated with any archive listed here.
