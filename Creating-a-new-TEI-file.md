## Schema declarations

All TEI files should start with the following three lines:
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://raw.githubusercontent.com/msdesc/consolidated-tei-schema/master/msdesc.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<?xml-model href="https://raw.githubusercontent.com/msdesc/consolidated-tei-schema/master/msdesc.rng" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
```
These can be copied and pasted verbatim and will not need updating when the schema is updated.

Using these in an XML-aware editor like Oxygen will mean errors will be highlighted with red underlining as you work on the file.

Ensure all files are validated before committing them to this repository.


## Manuscript Identifiers

The fourth line is usually the opening tag of the root element, which should look like this:
```
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="manuscript_UNIQUENUMBER">
```
The _UNIQUENUMBER_ must be replaced with a number which is unique across all the Fihrist collections. That is needed because the `xml:id` attribute is what gives manuscripts their persistent URLs on the new web site, instead of the transitory URLs the old web site used to generate.

Batches of manuscript IDs have been pre-allocated to member institutions and are kept in the [identifiers](https://github.com/fihristorg/fihrist-mss/tree/master/identifiers) folder. Follow the instructions in the readme in that folder.

Note, if you want to commit new files before they are ready to be published on the Fihrist web site, you can comment out the manuscript ID, which will prevent that record from being included when the Fihrist web site is next re-indexed. For example:
```
<TEI xmlns="http://www.tei-c.org/ns/1.0"><!-- xml:id="manuscript_123456"-->
```
Just remember to change it back when you do wish it to be published, e.g.:
```
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="manuscript_123456">
```

## Work Identifiers

It is not absolutely essential, but each `msItem` element can be given an `xml:id` attribute. By convention, the value is the filename (without the _.xml_) followed by _-itemX_ (or _-itemX-itemY_ for an `msItem` nested inside another `msItem`, or _itemX-itemY-itemZ_ when triply-nested, etc.) In multi-part manuscripts, the part number should also be included.

Examples:
```
<msItem xml:id="MS_Marsh_538-item2">
<msItem xml:id="WMS_Arabic_420-part1-item1-item4">
```
The first example is the second `msItem` in MS_Marsh_538.xml. The second example is the fourth child `msItem` within the first `msItem` in the first `msPart` in WMS_Arabic_420.xml

## Work Keys

The `xml:id` attribute of an `msItem` element is only for referring to the instance of a work inside the same TEI record. The "work_UNIQUENUMBER" IDs that suffix the URLs of work-pages in the Fihrist web site identify the works as an intellectual entity. These are assigned to abstract work in the authority files, which only the central Fihrist editor should modify. When cataloguing the instance of a work in a manuscript, first check if the same work in another manuscript is already on the Fihrist web site. If so, copy its "work_UNIQUENUMBER" into the `key` attribute of the `title` child element(s) of the `msItem`. Otherwise, create a blank key attribute (`key=""`). After you've committed and pushed your record, an unique ID will be generated, and the Fihrist editor will review it (to ensure it is indeed a unique work) and plug the new ID into the key attributes in your record.

Not all works need keys. If, for example, you are cataloguing a book of one hundred very short poems, you can choose to only add a `key` attribute to the `title` of the `msItem` for the whole poetry collection, and not the `title` of each child `msItem`. In that case, only one authority entry will be created.

## Person Keys

These work the same as work keys, except the `key` attribute should be created in `author` or `editor` (or, in contexts other than the originators of works, `persName`) elements. And, as well as searching the Fihrist web site for the person's name, also search (VIAF)[https://viaf.org/]. If you find them in VIAF, you can plug the VIAF ID into the `key` attribute, prefixed by "person_" (e.g. for the poet (Saʻdī)[https://viaf.org/viaf/100206721/], use `key="person_100206721"`).

Not all persons need keys. If, for example, you are recording a given-name mentioned in a text, which is not and can never be further identified, you can choose not to add a `key` attribute to the `persName`. In that case, no authority entry will be created for that name.

## Subject Keys

These work the same as work and person keys, except you can use any subject in the (Library of Congress Subject Headings classification)[https://id.loc.gov/authorities/subjects.html]. Search there and plug the LCSH ID into the `key` attribute, prefixed by "subject_" (e.g. for the topic of (cheese-making)[https://id.loc.gov/authorities/subjects/sh99005888.html], use `subject_sh99005888`).