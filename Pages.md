_Coming Soon..._

<!--
# Prerequisites
In order to edit the website, you need a GitHub account and to be a part of our team's GitHub organization. You can create an account at github.com, and talk to the current Head of Controls to add you to the organization.

# What are pages?
Pages are essentially markdown and HTML files in the repository parsed by Github/Jekyll and displayed as webpages on team3128.org. On the website, you can see that some pages are also home to several subpages. that are grouped (like our About and Members pages) should all live under the directory with the name of the group.

An explanation about how pages are organised in the repository can be found [here](https://github.com/Team3128/team3128.github.io/wiki/Website-Structure).

For pages to actually exist on the website (that is, you can access them without manually typing in a URL), they must be listed in the `pages.yml` file under the `_data` directory. The file works like a "list" that is readable by Jekyll, who magically applies the list to a pre-made format. Learn more about editing list files [here](https://github.com/Team3128/team3128.github.io/wiki/Lists).

## The Types of Pages
Jekyll parses the types of pages from the header at the top of all page files.

Types of pages that can be found on the website include:
* `default`
* `grouped_page`
* `single_page`
* `resource_page`
* `post`
* `people`
* `page`
* `homepage`

Grouped pages are used for pages with subpages such as About, Outreach, and Members. From experimentation, it would appear that the grouped page will not function properly if not placed in the `pages.yml` file, so the only pages categorised as "grouped pages" should be those that appear in the header.

Single pages are... single pages and should be used for individual pages/topics. This was the format for our old Outreach page; it looks like a grouped page without the sidebar for page selection.

The layout for these pages can be found in the `_layouts` directory of the repository, but due to the static nature of the website, these generally won't be in need of revisions.

# Editing Pages

## Changing Pages
Editing pages from the `pages.yml` file can be a two-step process involving the YAML file and the file in question that is being edited.

When editing pages, 

## Removing Pages

## Adding Pages

### General
### Adding to pages.yml
To add a page without having it show up explicitly, simply create a new `md` or `html` file under the appropriate directory. Each page in the `md` format will lead with a header:
<br>
```
---
layout: (page type)
title:
subtitle:
permalink:
---
```

The "page type" refers to the possible types of pages listed above.

Here's an example.

Let's say we are creating the page "Page." Page will be its own page, so it will follow the format `single_page`.

If "Page" is created in the main directory (i.e. no directory) with the proper page heading, the title can be simply Page. A subtitle is not necessary if you don't want one in this case.

For the sake of simplicity, the permalink for page will be `/page/`. This means that the link to access "Page" will be `team3128.org/page`. But if "Page" is created under the "About" directory, the link will be `team3128.org/about/page`. This applies across the board.

If "Page" is in the main directory, its header would look like this:

```
---
layout: (page type)
title:
subtitle:
permalink:
---
```

If you would like for a page to show up under a grouped page or in the header, it must be listed appropriately in the `pages.yml` folder. If "Page" To learn more about editing these types of files, visit here.
-->