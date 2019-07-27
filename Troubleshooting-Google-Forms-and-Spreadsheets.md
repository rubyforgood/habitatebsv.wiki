The 'healthy state' is for the form to be _linked_ to a particular spreadsheet to which it writes the form submissions. It can become _unlinked_ several ways:
* The individual sheet (with the purple Google Forms icon next to it) has been manually modified through Google Sheets. Depending on the modification, this can stop Google Forms from continuing to add submissions to the sheet.
* The form has been _explicitly_ unlinked in the Google Forms interface (described below).
* The form has been _explicitly_ unlinked in the Google Sheets interface (described below).

### Link
There are two different ways to link a Google Form to a Google Spreadsheet in Google Forms. Both are described (in part) at [Google's support page](https://support.google.com/docs/answer/2917686?hl=en).
* Linking to an existing spreadsheet
* Creating a new spreadsheet

#### Linking to an existing spreadsheet
If you're not starting from scratch, this might be the easier option.

On the Google Forms side, you'll do the following:
1. Open the form in Google Forms and navigate to the "Responses" tab.
2. Click the 3-vertical-dot menu icon in the top right, and then click "Select response destination".
3. In the dialog that pops up, click "Select existing spreadsheet" and then "Select".
4. Select the desired spreadsheet from the listing that follows.

There will now be a new "Form Responses _X_" sheet with the purple Google Forms icon in the spreadsheet you chose.

If the pre-existing spreadsheet already has a "Raiser-friendly format" sheet, you'll need to update the array formula in its `A2` cell. For example, if the formula previously pointed to `Form Responses 3` and our newly linked sheet is `Form Responses 4`, you'll need to change `A2` from, say, `=ARRAYFORMULA('Form Responses 3'!A2:Z1000)` to `=ARRAYFORMULA('Form Responses 4'!A2:Z1000)`.

#### Creating a new spreadsheet
**TODO**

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