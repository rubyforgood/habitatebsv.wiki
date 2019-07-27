The 'healthy state' is for the form to be _linked_ to a particular spreadsheet to which it writes the form submissions. It can become _unlinked_ several ways:
* The individual sheet (with the purple Google Forms icon next to it) has been manually modified through Google Sheets. Depending on the modification, this can stop Google Forms from continuing to add submissions to the sheet.
* The form is new or a copy of a pre-existing form.
* The form has been _explicitly_ unlinked in the Google Forms interface (described below).
* The form has been _explicitly_ unlinked in the Google Sheets interface (described below).

---

_**Note**: If you find that you're Google Form Submissions are not in your linked Google Sheet, you may be unlinked. It would be best to unlink and link the form and sheet again._

---

### Link
There are two different ways to link a Google Form to a Google Spreadsheet in Google Forms. Both are described (in part) at [Google's support page](https://support.google.com/docs/answer/2917686?hl=en).
* Linking to an existing spreadsheet
* Creating a new spreadsheet

#### Linking to an existing spreadsheet
If you're not starting from scratch, this might be the easier option.

On the Google Forms side, you'll do the following:

1. Open the form in Google Forms and navigate to the "Responses" tab.
2. Click the 3-vertical-dot menu icon in the top right, and then click "Select response destination".
3. In the dialog that pops up, click "Select existing spreadsheet" and then "SELECT".
4. Select the desired spreadsheet from the listing that follows.

There will now be a new "Form Responses _X_" sheet with the purple Google Forms icon in the spreadsheet you chose.

If the pre-existing spreadsheet already has a "Raiser-friendly format" sheet, you'll need to update the array formula in its `A2` cell. For example, if the formula previously pointed to `Form Responses 3` and our newly linked sheet is `Form Responses 4`, you'll need to change `A2` from, say, `=ARRAYFORMULA('Form Responses 3'!A2:Z)` to `=ARRAYFORMULA('Form Responses 4'!A2:Z)`.

#### Creating a new spreadsheet
Similar to linking a pre-existing spreadsheet, start with the following in Google Forms:

1. Open the form in Google Forms and navigate to the "Responses" tab.
2. Click the 3-vertical-dot menu icon in the top right, and then click "Select response destination".

Next:

3. In the dialog that pops up, select "Create a new spreadsheet" and edit/input the desired name.
4. Click "CREATE".
5. Navigate to the newly created spreadsheet by clicking on the green Google Sheets icon under the "Responses" tab.

In the spreadsheet,

6. Add a sheet by clicking the small plus-sign icon at the bottom left of the app.
7. Rename the new sheet (`Sheet2`) by selecting the dropdown next to its title, clicking "Rename", and entering `Raiser-friendly format`.
8. On the first row, enter the Raiser-friendly headers corresponding to the human-friendly headers in `Form Response 1`
9. In cell `A2`, paste the following formula: `=ARRAYFORMULA('Form Responses 1'!A2:Z)`.

### Unlink
You can explicitly unlink the Google Form and Spreadsheet through either of the Google Forms or Google Spreadsheet interfaces.

Note: Unlinking doesn't remove the linked spreadsheet's existing sign-ins—it just stops the form from sending additional sign-ins there.

#### Via Google Forms
This is the method described by [Google's support page](https://support.google.com/docs/answer/2917686?hl=en).

1. Open the form in Google Forms and navigate to the "Responses" tab.
2. Click the 3-vertical-dot menu icon in the top right, and then click "Unlink form".
3. Click "Unlink" in the dialog box that pops up. 

#### Via Google Spreadsheets
1. Click the small dropdown icon on the specific sheet within the spreadsheet that is linked (i.e., the one that has the purple Google Forms icon next to a name like `Form Responses 1`) and select "Unlink form".
2. Click "OK" in the dialog that pops up.