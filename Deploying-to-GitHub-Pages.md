[GitHub Pages](https://pages.github.com/) is a GitHub hosted approach of hosting static web content.

### Prerequisites:

- To access the `Settings` tab, make sure you have admin access to the repo.

### Instructions

1. Go to your project's repository on GitHub
2. Make sure you have an `index.html` file in the root of your repository on the master branch. This will be the entry point for the site when deployed to Pages.
3. Click on the `Settings` tab.
4. Scroll down to the section titled `GitHub Pages`
5. Under the `Source` section, click the button dropdown and select `master branch`
6. Wait a minute or two and the link to your Pages site should be listed right above the `Source` option 🎉🎉🎉
    1. It's possible that the build could fail for a number of different reasons. The most common being invalid content being used. Any issues with the build will also appear right above the `Source` option. For more information about debugging failed Pages builds, check out [Troubleshooting GitHub Pages Builds](https://help.github.com/en/articles/troubleshooting-github-pages-builds).
7. (Optional but suggested): Select the checkbox `Enforce HTTPS` at the bottom of the `Github Pages` section.
    1. This works out of the box without a custom domain. With a custom domain, you will need to do a little more work for this.

### Deploying Your Pages Site to a Custom Domain

After following the steps above, do the followings steps to deploy to a custom domain:

1. Go to `Settings` on your repo
2. Under the `Custom Domain` part of the GitHub Pages section, enter the name of the custom domain you plan on using (this MUST be a domain that you own). Click save.
3. Push a new single-line file named `CNAME`, with the following content:
    ```
    <insert-your-custom-domain>
    ```
4. You should now be able to view your custom domain and see your GitHub Pages site 🎉 (note that this can take anywhere from 30 minutes to a day)

### More Information

For more information or help with Github Pages, check out their documentation [here](https://help.github.com/en/categories/github-pages-basics).