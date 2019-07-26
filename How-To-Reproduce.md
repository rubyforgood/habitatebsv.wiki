## Setting Up Github Pages

## Reading Sites from Google Sheets

Find JSON public URL for google sheets. The example one which we are using looks like `https://spreadsheets.google.com/feeds/list/1nntWrfeSWDfaRAnRjz2CD6VGFnMeKJBYbDqm6i33lr0/od6/public/values?alt=json`

Fetch JSON data from there, transform into an array of objects that contain a site code and the redirect url.

The input element will check against the above array of objects for the site code, and if found, it will redirect to its corresponding redirect URL