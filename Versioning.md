
Versioning system currently is working for CMS Pages and Blocks and looks like this
```
home:
  page:
    -
      source: app/etc/configurator/Pages/content/home.phtml
      title: Home Page
      page_layout: 1column
      is_active: 1
      meta_title: "This Is Meta title"
      version: 1
```
Simply add `version: <version_nr>` and it will update for create mode if the version is higher than what has been run previously (versions for each page/block are stored in DB)  version_nr should be integer (didn't think we need to make it more complex with something like major.minor.patch)