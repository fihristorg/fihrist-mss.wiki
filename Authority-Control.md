## Updating additions files

Before the Fihrist web site can be re-indexed each week, the authority files must be updated. This is so that authority entries are created for all the new key attributes added to TEI records for works, persons, and subjects by cataloguers over the past week.

This is done by the person running the re-indexing, not the editor of the authority files. But it is included here to give a complete picture of the entire process. It is achieved by running a script. The script finds any author/editor/persName tags with a new VIAF-based ID in their key attribute (e.g. `key="person_12345678"`) and adds them to the _persons_additions.xml_ file in the authority folder. Likewise, new LCSH-based IDs in key attributes of term elements are added to _subjects_additions.xml_. Finally, any blank key attributes (i.e. `key=""`) for persons or titles of works will have a unique local ID generated for them, and are also added to the appropriate *_additions.xml file. 

1. Pull the latest changes from GitHub to your local copy.
2. `cd processing`
3. `./update-authority-files.sh`
4. If the script reports "XQuery failed" then look in _update-authority-files.log_. Mostly likely a TEI record (or possibly one of the authority files) is broken. Inform the person who last edited it, then try again when they've fix it.
5. Commit and push the modified authority files to GitHub.

The additions files are effectively a queue of new entries awaiting editorial review, as described below.

## Reviewing additions files
There are currently three additions files: persons, works and subjects.
These contain new system generated identifiers or identifiers imported from VIAF as (@xml:id)s.
For example:
*  `person xml:id="person_f7927"` or `person xml:id="person_120703673"` for personal names
*  `bibl xml:id="work_22333"` for titles
*  `item xml:id="subject_sh85062204"` for subject headings

Entries in the additions files include at least one comment (displayed in green):
The relative file path(s) to the TEI record(s) containing the relevant element . 
For example:
*  `!-- ../collections/the%20university%20of%20manchester%2FPersian_MS_500.xml#Persian_MS_500%2Ditem1%2Ditem40 --`
Or comments suggesting possible duplication, for example: 
* `!-- POSSIBLE DUPLICATE OF: persons_base.xml#person_f7891 --`
* `!-- POSSIBLE DUPLICATE OF: works_base.xml#work_20170 --`



## Updating key attributes in TEI records

This is a manual process. Open the additions file, and the base file for the elements for which new @key s have been generated (i.e. persons_additions and persons_base or works_additions and works_base). Retrieve the TEI record by placing the curser in the comment (relative path) of the additions file and click Ctrl+Enter (for Windows).

It's best to have only three files open : additions, base and TEI record.  

The @key for new names and titles in the TEI record is likely to be empty: `persName key=""`. `title key=""`

Copy the value of the xml:id (from the element in the additions file) and paste it into the empty @key (of the respective element) in the TEI record.

For example copy `person_f7927` from `person xml:id="person_f7927"` in the additions file and paste it into the empty @key in the TEI record file:
`persName key="person_f7891"` or `author key="person_f7891"`

Ensure no @key for the same value is left empty as this will create ambiguities! All encoded occurrences of the same person (or work), regardless of variations in form or language must contain the value corresponding to the xml:id in the additions file. 

When the new identifier is entered in the TEI record:
1. save the TEI record.
2. grab the entire element (i.e. `person`/`bibl`/`item` respectively!) from the additions file
3. paste the element in the base file (click Enter twice to leave an empty line between elements) 

Note:
`person`s with VIAF IDs, should have the identifier entered in the record at the time of creation. The entries from the persons_additions file can therefore be transferred to the persons_base file without further editing of the TEI record file.
`items` from the subjects_additions file can also be grabbed and pasted into the subjects_base file without further editing of the TEI record file unless duplications or ambiguities are detected.
`bibl`IDs from the works_additions file must always be entered manually in the TEI record file before the element `bibl` is pasted in the works_additions file.  
  



## Deduplicating
When the same person or work is represented more than once in the respective base file or given a new identifier in the additions file, the entry must be deduplicated. For persons, give precedence to the entry, which contains a VIAF ID. If all duplicates contain local IDs (for example works), select the one represented in the largest number of records to be kept in the base file.
Grab the duplicate entries and paste them in to the deletions file with an @sameAs denoting the ID number, which remains in the base file, for example:
* `person xml:id="person_f7881" sameAs="persons_base.xml#person_f7872 `
Transfer any additional variants of the name (or title for `works`) to the base file. The relative path comments may also be moved to the base file.
Open the TEI record containing the @keys with the deleted IDs and overwrite these with the ID, which remains in the base file. 

  



## Disambiguating



