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



## Updating key attributes in TEI records



## Deduplicating



## Disambiguating



