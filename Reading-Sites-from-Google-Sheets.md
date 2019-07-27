## Preparation
Create a public Google Sheets to store site data similar to [the eb/sv habitat sheet](https://docs.google.com/spreadsheets/d/1nntWrfeSWDfaRAnRjz2CD6VGFnMeKJBYbDqm6i33lr0/edit#gid=0).
To add sites, follow [these instructions](https://github.com/rubyforgood/habitatebsv/wiki/Adding-a-New-Work-Site).

## Reading from Sheets
Find JSON public URL for google sheets. The example one which we are using looks like `https://spreadsheets.google.com/feeds/list/1nntWrfeSWDfaRAnRjz2CD6VGFnMeKJBYbDqm6i33lr0/od6/public/values?alt=json`

Fetch JSON data from there, transform into an array of objects that contain a site code and the redirect url. We do the fetching and transformation in this JS module https://github.com/rubyforgood/habitatebsv/blob/master/SiteData.js. It takes in a URL, and sends back a promise which gets resolved to the array of objets mentioned above.

The input element will check against the above array of objects for the site code, and if found, it will redirect to its corresponding redirect URL. We do this here https://github.com/rubyforgood/habitatebsv/blob/master/index.js#L16-L25