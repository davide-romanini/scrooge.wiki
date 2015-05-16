Semantic mapping of the Inducks database
==

The reference documentation for the inducks database is [here](http://bolderbast.inducks.org/xh8.html).
Its rich metadata is difficult to map in a single semantic ontology.
I chose the following vocabularies for initial research and implementation:

 - [bib.schema.org (bib)](https://www.w3.org/community/schemabibex/wiki/Bib.schema.org-1.0)
 - [Comic Book Ontology (cbo)](https://comicmeta.org/cbo/)
 - [schema.org (schema)](https://schema.org)
 - [Dublin Core (dc)](http://dublincore.org/documents/dces/)
 - [Prism](http://www.prismstandard.org/specifications/3.0/)

Publication
==

Ref: http://bolderbast.inducks.org/cct_inducks_publication.html

The publication concept is the same of a `bib:ComicSeries`.

|inducks property | semantic mapping | comments |
|-----------------|------------------|----------|
| circulation     | ?                |used only in one publication `fi/TS`|
| countrycode     | cbo:country ||
| languagecode    | schema:inLanguage |must conform to BCP47, mostly seem already fine|
| numbersarefake  | ?                ||
| publicationcode | dc:identifier ||
| publicationcomment| schema:comment ||
| size            | dc:format ||
| title           | schema:name ||

Other attributes taken from related tables:

|table | column | semantic mapping | comments |
|------|--------|------------------|----------|
|publicationname| publicationname | schema:alternateName| one-to-many|
|publicationcategory|category|schema:category|one-to-many|
|publicationurl|url|schema:url|one-to-many, dereferencing `sitecode+url`|
|publicationjob|personcode|schema:contributor|always maintainer, no comments, using roles|
|publishingjob|publisherid|schema:publisher|inferred from related issues|

`schema:category` is defined for `schema:Product`. We should add this type too.

### Examples

```
  <#PM> a bib:ComicSeries  
```