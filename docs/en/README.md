<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# arabic_search

**Search in a program's own documents that knows Arabic words: their stems, roots and broken plurals**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A program indexes its documents and searches them the way an Arabic reader expects: who types «فاتورة» finds «فواتيرهم» and «بالفاتورة», and is told where they are in the text and why they match. The package builds on the normalization of the package arabic.

## Features

- The analysis of a word: the conjunctions, prepositions and article before it, the pronouns and the endings of dual, plural, feminine and nisba after it, its stem, its pattern and its root of three or four letters, with weak letters, doubled letters and hamzas. The possible readings come in order
- Broken plurals by their patterns, each with the singulars it may have
- Four levels of matching: as written, normalized, by the stem and by the root. The level is chosen when searching, not when indexing
- Exceptions and synonyms the program adds, also synonyms of several words, and stop words that are changed while the index is full
- Documents with fields and weights that are added, replaced and deleted, their text kept or not
- Results ranked with BM25 over all fields, in pages and with an exact total
- Phrases and words near each other, all words, any word or none, beginnings of words, wildcards, tolerance to spelling mistakes, search while the user types, completion of a word and correction of a query
- A query the user types with Arabic or English operators, of which nothing is refused, or that the program builds
- Arabic, Latin and numbers in one text. A number is the same in any digits and with any separators
- For each result its places in the original text in bytes, the reason of each match, and a snippet with the words marked, as text or for a web page
- An index is saved to a file with a version and a checksum, and a damaged file is refused with an error, in Arabic and English

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add arabic_search
```

## Modules

The module `arabic_search` is enough to use the package. Only `arabic_search.failure` is imported by itself.

| Module | Arabic name | Contents |
|---|---|---|
| `arabic_search.index` | `بحث_عربي.فهرس` | The index, its fields and its documents |
| `arabic_search.document` | `بحث_عربي.مستند` | A document and the texts of its fields |
| `arabic_search.search` | `بحث_عربي.بحث` | The search, and the places and the snippet in a text the program gives |
| `arabic_search.query` | `بحث_عربي.استعلام` | Building a query, and the levels of matching |
| `arabic_search.parser` | `بحث_عربي.محلل_الاستعلام` | Reading what the user types |
| `arabic_search.options` | `بحث_عربي.خيارات` | The level, the tolerance, the page, the snippet and the ranking |
| `arabic_search.results` | `بحث_عربي.نتائج` | The results, their places and their reasons |
| `arabic_search.snippet` | `بحث_عربي.مقتطف` | The snippet and its marks |
| `arabic_search.suggestion` | `بحث_عربي.اقتراح` | Completing a word and correcting a query |
| `arabic_search.language` | `بحث_عربي.لغة` | Exceptions, synonyms, stop words, and the form a word is searched in |
| `arabic_search.analysis` | `بحث_عربي.تحليل` | The readings of a word |
| `arabic_search.storage` | `بحث_عربي.تخزين` | Saving an index and loading it |
| `arabic_search.error` | `بحث_عربي.أخطاء` | Errors and their messages |
| `arabic_search.failure` | `بحث_عربي.فشل` | The error as the general failure type |

## Writing a query

| Written | Meaning |
|---|---|
| Two words with a space between them | Both, or either where the program chose so |
| `و` or `AND` or `+` | Both. A `+` before a word asks for it even if it is a stop word |
| `أو` or `OR` or `\|` | Either. `AND` binds closer |
| `ليس` or `NOT`, or `-` before a word | What does not have it |
| `( )` | Groups parts |
| `" "` or `« »` | A phrase. `~3` after it is how far its words may be apart |
| `field:` before a word, a phrase or a parenthesis | In that field only |
| `*` and `؟` or `?` inside a word | Any letters, and one letter |
| `~` or `~2` after a word | With one spelling mistake or two |
| `=` before a word or a phrase | As written, with its marks and hamzas |
| `^2` after a part | Its weight in the ranking |
| `\` before a sign | The sign is a character and no operator |

## Notes

- The package has no dictionary. A pattern tells a broken plural when it is never anything else, as فواعيل, فعلاء and أفعال are, and does not when singulars have it too, as they have فعال and فعل: «نقاط» has the pattern of «كتاب». The usual plurals of this kind are among the package's exceptions; the program adds others, or they are found at the level of the root.
- A root is an ordered guess and not the word of a dictionary: a word may allow two roots, and both are searched, and the level of the root may bring together words of distant meanings. It is the widest level and the least exact. The usual one is the stem.
- A stem has no feminine ending, so «مكتب» and «مكتبة» meet at the level of the stem; the closer match comes first in the ranking.
- Words that are not Arabic match by their letters, small and capital alike and without accents. Their plurals are not brought back to singulars.
- A point and a hyphen between letters separate, so the name of a file is two words, and a word with a separator is asked for as a phrase. A text without spaces between its words, as in Chinese, is not cut.
- Zeros at the end of a fraction are left out. A number with more than one point is a date or a serial number and stays as it is. A Latin comma before three digits separates thousands, before anything else it begins a fraction.
- Stop words are in the index. A query leaves them out when it has other words, and a phrase does not.
- Unasked, one mistake is allowed in a word of four letters and two from eight letters on, and only for a word that finds nothing. None is allowed in a number. Two is the most that can be asked for.
- The beginning of a word and a pattern stand for 1024 words at most, those of most documents first, and a misspelled word for fifty.
- A question mark at the end of a word is that of a question and stands for no letter.
- An index has at most 64 fields, and a field of a document at most 4194303 words. A synonym of several words does not take the place of a word inside a phrase.
- The whole index is in memory, and is saved and loaded as a whole. The new file is written beside the old one and then takes its place.
- After a change of the exceptions the index is given its language again and its words are analysed; the documents are not read again.
- An index is not searched by several threads while one of them writes to it. Results are not counted in groups and not sorted by a date or a field; that is for the program.

## Dependencies

Installed automatically: [arabic](https://github.com/supax0/arabic), [checksum](https://github.com/supax0/checksum) and [unicode_normalization](https://github.com/supax0/unicode_normalization)

## License

[MIT](../../LICENSE). [NOTICE](../../NOTICE) has the notices of the projects the package follows
