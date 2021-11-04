1. Run Oxygen XML Editor. These instructions should work with version 19 or higher, possibly some earlier versions. It does not work for the simplified Oxygen XML Author.
2. If you haven't already, go to **Project > New Project** and create a project in the _fihrist-mss_ folder.
3. Open any XML file inside the _collections_ subfolder.
4. Go to **Document > Transformation > Configure Transformation Scenario(s)**.
5. Click **New** and select **XML transformation with XSLT**.
6. Give it a **Name** of your choosing (e.g. "Preview Fihrist").
7. Click the folder icon next to the **XSL URL** field.
8. Navigate to _processing_ subfolder of _fihrist_mss_, select _previewManuscript.xsl_, and click **Open**.
9. Select _Saxon-PE 9.x.x.x_ in the **Transformer** drop-down.
10. Go to the **Output** tab.
11. In the _Output_ file section, select **Save as** and click the folder icon to the right.
12. Find somewhere on your local machine to save a temporary HTML file (e.g. the Desktop), enter a **File Name** (e.g. fihrist_preview.html), and click **Save**
13. Select **Open in Browser/System Application** then **Saved file**.
14. Unselect all options in the _Show in results view as_ section.
15. Click **OK** then **Save and close**.

You will now be able preview the TEI document you have open by selecting **Document > Transformation > Apply Transformation Scenario(s)**, or pressing Ctrl+Shift+T, or clicking a red play icon in a white circle in one of the toolbars. It will open in your default web browser.

For each different TEI file you open, you will have to select which transformation to apply when previewing (it will be one of the options presented in a list, named whatever name you chose in step 6). Select it and click the **Apply associated** button. Then each subsequent preview of the same file will simply open it in your web browser.