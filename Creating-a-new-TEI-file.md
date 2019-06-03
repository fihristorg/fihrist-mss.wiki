## Schema declarations

All TEI files should start with the following three lines:
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://raw.githubusercontent.com/bodleian/consolidated-tei-schema/master/msdesc.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<?xml-model href="https://raw.githubusercontent.com/bodleian/consolidated-tei-schema/master/msdesc.rng" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
```
These can be copied and pasted verbatim and will not need updating when the schema is updated.

Using these in an XML-aware editor like Oxygen will mean errors will be highlighted with red underlining as you work on the file.

Ensure all files are validated before committing them to this repository.


## Manuscript Identifier

The fourth line is usually the opening tag of the root element, which should look like this:
```
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="manuscript_UNIQUENUMBER">
```
The _UNIQUENUMBER_ must be replaced with a number which is unique across all the Fihrist collections. That is needed because the `xml:id` attribute is what gives manuscripts persistent URLs on the new web site, instead of the transitory URLs the old web site used to generate.

Batches of unique numbers are allocated to member institutions by a spreadsheet maintained by Yasmin Faghihi. Email her direct or ask on the Fihrist mailing list.

Note, if you want to commit new files before they are ready to be published on the Fihrist web site, you can comment out the manuscript ID, which will prevent that record from being included when the re-indexing script is next run. For example:
```
<TEI xmlns="http://www.tei-c.org/ns/1.0"><!-- xml:id="manuscript_123456"-->
```
Just remember to change it back when you do wish it to be published, e.g.:
```
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="manuscript_123456">
```

## Work Identifiers
It is not absolutely essential, but aach `msItem` element should be given an `xml:id` attribute. The value should be the filename (without the _.xml_) followed by _-itemX_ (or _-itemX-itemY_ for an `msItem` nested inside another `msItem`, or _itemX-itemY-itemZ_ when triply-nested, etc.) In multi-part manuscripts, the part number should also be included.

Examples:
```
<msItem xml:id="MS_Marsh_538-item2">
<msItem xml:id="WMS_Arabic_420-part1-item1-item4">
```
The first example is the second `msItem` in MS_Marsh_538.xml. The second example is the fourth child `msItem` within the first `msItem` in the first `msPart` in WMS_Arabic_420.xml