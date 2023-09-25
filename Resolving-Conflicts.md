If you get a message in GitHub Desktop that says:

> There are unresolved conflicts in the working directory

That means someone else has edited the some of same records that you have, and committed and pushed their changes between the last time you pulled from GitHub, and your attempt to push your changes. Wherever their changes and yours overlap, it will have modified your local copies of the TEI files to contain both versions of the affected lines. This is more likely the longer you leave it between pushing changes.

If you use Oxygen XML editor then the recommended procedure for resolving conflicts in TEI records is:

1. Right-click on the subfolder of "collections" which contains the files you have recently edited and select Validate > Check Well-formedness. Wherever Git has modified the files, it will have broken the XML, so the well-formedness checker will find them for you.
2. You need to review each instance and decide whether to keep your version, the other person's version, or merge the two into one. For example, you might find the authority file editor has changed the key attribute values of persons mentioned in a description which your have rewritten. In that case, you should plug their key attribute values into your descriptions (unless you disagree with them, in which case try finding the correct person on VIAF or the Fihrist web site, or leave the key attribute empty to generate a new person entry.)
3. Delete the bits you don't want to keep, including the markers that Git has added to delimit the two versions.
4. Validate each file before saving.
5. Once all conflicts have been fixed, you should be able to push your changes to GitHub.