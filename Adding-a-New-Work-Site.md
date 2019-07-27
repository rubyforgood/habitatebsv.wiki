This section will cover how to add a new work site so our volunteers can input its site code and get redirected to the correct google forms.

## Definitions
* Site: a row in the "Pre-Filled Form Links" google sheets consisting of a site name, pre-filled url, and a site code
* Site name: name of this site (for your records)
* Pre-filled url: url for the google forms that is pre-filled with desired values (like site name, time in, time out, check opt-in for newsletter)
* Site code: 4-digit, numerical code without leading zeroes representing the code of the site. This is what your volunteers will input to get redirected to the form, and thus what you will have to communicate at the site (maybe in a huge sign with the 4-digit code).

## Adding a new site in google sheets
As previously explained in the overview, the static site reads from our "Pre-Filled Form Links" google sheets to accept site codes and redirect the user to the correct google forms. To add a new site we need to create a pre-filled link, and then add a new row to google sheets:

### Creating a pre-filled link
1. Open up the volunteer sign up google forms
2. Click on "get pre-filled link" from the menu at the top right:

![get pre-filled link button tutorial](https://github.com/rubyforgood/habitatebsv/blob/master/docs/images/prefill-link-page.gif?raw=true)

3. Go down the form and under _Site_ add the site name
4. Add _Time In_ and _Time Out_ if desired
5. Check _Opt-In to our newsletter_ under _Newsletter_. (Note: See the [link caveat](#link-caveat-footnote) below.)

6. If you have pre-filled all your desired values, scroll all the way down and select "Get Link"
7. When the notification at the bottom displays, click on "Copy Link". The link will now be in your clipboard.

![get pre-filled link tutorial](https://github.com/rubyforgood/habitatebsv/blob/master/docs/images/copy-prefill-link.gif?raw=true)

### Adding a new site row to google sheets
1. Navigate to the "Pre-Filled Form Link" google sheets
2. On a new row, paste the pre-filled link that was copied to your clipboard, from step 7 of create a pre-filled link, to the _Pre-filled URL_ column.

_note: shortcut to paste is `cmd + v` in mac and `ctrl + v` in windows_

3. Add a site name to your new row (preferably the same that you pre-filled in the google sheets)
4. Add a site code to your new row
5. Once all three cells in your row are added, click out of the cells and make sure the sheets saved:

![add new row tutorial](https://github.com/rubyforgood/habitatebsv/blob/master/docs/images/add-site-row.gif?raw=true)

6. Head on over to the volunteer sign up page, enter your site code, and make sure you're redirected to google forms and your information is pre-filled!


- - -

<a name="link-caveat-footnote">**Link caveat**</a>: Remember to test the pre-filled form links!

Also, certain kinds of changes to the form can break previously working pre-filled links. For instance, changing the wording of the newsletter field (e.g., changing `Opt-In to our newsletter` to `Subscribe to newsletter`) will break any pre-baked links' ability to automatically opt-in to the newsletter.