## Updating additions files

Before the Fihrist web site can be re-indexed each week, the authority files must be updated. This is so that authority entries are created for all the new key attributes added to TEI records for works, persons, and subjects by cataloguers over the past week.

This is achieved by running a script. Any author/editor/persName with a new VIAF-based ID in their key attribute (e.g. `key="person_12345678"`) will be added to the _persons_additions.xml_ file in the authority folder. Any blank key attributes (i.e. `key=""`) will have a unique local ID generated for them, and also added to the appropriate *_additions.xml file. 

1. Pull the latest changes from GitHub to your local copy.
2. `cd processing`
3. `./update-authority-files.sh`
4. If the script reports "XQuery failed" then look in _update-authority-files.log_. Mostly likely a TEI record (or possibly one of the authority files) is broken. Inform the person who last edited it, then try again when they've fix it.
5. Commit and push the modified authority files to GitHub.

The additions files are effectively a queue of new entries awaiting editorial review.

## Reviewing additions files
There are currently three additions files: persons, works and subjects.
These contain new system generated identifiers (@xml:id)s.
For example: `person xml:id="person_f7927"`.
Each entry in the additions file also includes at least one comment (displayed in green), which contains the file path (relative path) to the TEI file where the person is recorded. 
For example: `!-- ../collections/the%20university%20of%20manchester%2FPersian_MS_500.xml#Persian_MS_500%2Ditem1%2Ditem40 --`
Click Ctrl+Enter (for Windows) to retrieve the TEI record file in the XML editor (Oxygen).
At the time of reviewing, the @key in the TEI record is likely to be empty: `persName key=""`.
The new identifier will be added manually as the @key value (for the respective respective elements).

For example for `person xml:id="person_f7927"`, grab (cut) person_ID from the additions file and paste it into the empty @key in the TEI record file:
`persName key="person_f7891"` or `author key="person_f7891"`

Make sure all encoded occurrences of the same person (or work), regardless of variations in form or language contain the same @key value (i.e. corresponding to the xml:id in the additions file). Using the search function, search the TEI record for a single component of the name (or work) to ensure no @key is left empty as this will create ambiguities!

When the new identifier is entered in the TEI record file:
1. save the TEI record file.
2. grab the entire element (i.e. `person`/`bibl`/`item` respectively!) from the additions file
3. paste the element in the base file (click Enter twice to leave an empty line) 

Note:
`person`s with VIAF IDs, should have the identifier entered in the record at the time of creation. The entries from the persons_additions file can therefore be transferred to the persons_base file without further editing of the TEI record file.
`items` from the subjects_additions file can also be grabbed and pasted into the subjects_base file without further editing of the TEI record file unless duplications or ambiguities are detected.
`bibl`IDs from the works_additions file must always be entered manually in the TEI record file before the element `bibl` is pasted in the works_additions file.  
  


 



## Updating key attributes in TEI records



## Deduplicating



## Disambiguating



