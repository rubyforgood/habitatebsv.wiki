## Preparation
Create a public Google Sheets to store site data similar to [the eb/sv habitat sheet](https://docs.google.com/spreadsheets/d/1nntWrfeSWDfaRAnRjz2CD6VGFnMeKJBYbDqm6i33lr0/edit#gid=0).
To add sites, follow [these instructions](https://github.com/rubyforgood/habitatebsv/wiki/Adding-a-New-Work-Site).

## Reading from Sheets
Find JSON public URL for google sheets. The example one which we are using looks like `https://spreadsheets.google.com/feeds/list/1nntWrfeSWDfaRAnRjz2CD6VGFnMeKJBYbDqm6i33lr0/od6/public/values?alt=json`

Fetch JSON data from there, transform into an array of objects that contain a site code and the redirect url. We do the fetching and transformation in this JS module https://github.com/rubyforgood/habitatebsv/blob/master/SiteData.js. It takes in a URL, and sends back a promise which gets resolved to the array of objets mentioned above.

The input element will check against the above array of objects for the site code, and if found, it will redirect to its corresponding redirect URL. We do this here https://github.com/rubyforgood/habitatebsv/blob/master/index.js#L16-L25

- - -


## Expert user extras
### Site Code validation
The spreadsheet we created has a formula for rejecting non-unique site codes. We added this since, if a non-unique code were entered, the front-end lookup logic will fail, which could be problematic for users to debug and fix.

The formula can be added as a custom formula data validation on the Site Code column. In our spreadsheet, the `Custom Formula is` data validation is `=COUNTIF($C$2:C, "="&C2) < 2` (since first site code entry is in `C2`).

We also set the validation to reject invalid inputs, displaying "Site Code must be unique."

![adding Site Code validation in pre-filled link Sheet](https://raw.githubusercontent.com/rubyforgood/habitatebsv/master/docs/images/prefill-link-page-site-code-validation.gif)

### Auto-generating pre-filled form links
We explored allowing our users to enter their pre-fill values directly in the sheet to be able to more quickly add and edit sites. We held off for the time being—we don't yet know that they'll have enough work sites to justify the possibility that they might need to debug the spreadsheet formulas if they make changes to their form.

For other organizations with many work sites and a spreadsheet-formula-savvy user at-hand, this could be worth exploring.

An example of this format is at https://docs.google.com/spreadsheets/d/1ToSpFNvvAiUXfJ_HWYkKR9jvBAZfrY7WEVm3mNtbQuo/edit?usp=sharing

To use for your organization, you will need to generate an initial pre-filled form link from Google Forms and then populate the dark-gray cells in the top two rows based on the elements in the form link.

An example link for us looked like

```
https://docs.google.com/forms/d/e/XXXX/viewform?usp=pp_url&entry.63906592=08:00&entry.1653096656=17:00&entry.454249740=Home+Repair&entry.440105417=1234&entry.489088395=Building+better+buildings&entry.2039308245=Opt-In+to+our+newsletter
```

You'll put the 'base url' (everything up until the first `&`: `https://docs.google.com/forms/d/e/XXXX/viewform?usp=pp_url`) in `D1`. Then, you'll need to extract each of the 'entry codes' and place them in the corresponding cells in `G2` through `K2`.

For example, to generate the link above in Google Forms, I had entered `Building better buildings` as the Group Name. Finding `&entry.489088395=Building+better+buildings` in the pre-filled link, I enter `489088395` in `J2`, the entry code cell under 'Group Name'.

Also, as alluded to in [the caveat in Adding a New Work Site](https://github.com/rubyforgood/habitatebsv/wiki/Adding-a-New-Work-Site#link-caveat-footnote), the ability to opt-in to the newsletter is sensitive to the exact newsletter subscription wording in the Google Form. You'll need that _exact_ wording in cell `D2`.
