---
layout: page
title: How To Use Hyde Template
---
# How to apply Hyde

Hyde is a brazen two-column [Jekyll](http://jekyllrb.com) theme that pairs a prominent sidebar with uncomplicated content. It's based on [Poole](http://getpoole.com), the Jekyll butler.

![Hyde screenshot](https://f.cloud.github.com/assets/98681/1831228/42af6c6a-7384-11e3-98fb-e0b923ee0468.png)


## Contents

- [Usage](#usage)
- [Options](#options)
  - [Sidebar menu](#sidebar-menu)
  - [Sticky sidebar content](#sticky-sidebar-content)
  - [Themes](#themes)
  - [Reverse layout](#reverse-layout)
- [Development](#development)
- [Author](#author)
- [License](#license)


## Usage

Hyde is a theme built on top of [Poole](https://github.com/poole/poole), which provides a fully furnished Jekyll setup—just download and start the Jekyll server. See [the Poole usage guidelines](https://github.com/poole/poole#usage) for how to install and use Jekyll.


## Options

Hyde includes some customizable options, typically applied via classes on the `<body>` element.


### Sidebar menu

Create a list of nav links in the sidebar by assigning each Jekyll page the correct layout in the page's [front-matter](http://jekyllrb.com/docs/frontmatter/).

```
---
layout: page
title: About
---
```

**Why require a specific layout?** Jekyll will return *all* pages, including the `atom.xml`, and with an alphabetical sort order. To ensure the first link is *Home*, we exclude the `index.html` page from this list by specifying the `page` layout.


### Sticky sidebar content

By default Hyde ships with a sidebar that affixes it's content to the bottom of the sidebar. You can optionally disable this by removing the `.sidebar-sticky` class from the sidebar's `.container`. Sidebar content will then normally flow from top to bottom.

```html
<!-- Default sidebar -->
<div class="sidebar">
  <div class="container sidebar-sticky">
    ...
  </div>
</div>

<!-- Modified sidebar -->
<div class="sidebar">
  <div class="container">
    ...
  </div>
</div>
```


### Themes

Hyde ships with eight optional themes based on the [base16 color scheme](https://github.com/chriskempson/base16). Apply a theme to change the color scheme (mostly applies to sidebar and links).

![Hyde in red](https://f.cloud.github.com/assets/98681/1831229/42b0b354-7384-11e3-8462-31b8df193fe5.png)

There are eight themes available at this time.

![Hyde theme classes](https://f.cloud.github.com/assets/98681/1817044/e5b0ec06-6f68-11e3-83d7-acd1942797a1.png)

To use a theme, add anyone of the available theme classes to the `<body>` element in the `default.html` layout, like so:

```html
<body class="theme-base-08">
  ...
</body>
```

To create your own theme, look to the Themes section of [included CSS file](https://github.com/poole/hyde/blob/master/public/css/hyde.css). Copy any existing theme (they're only a few lines of CSS), rename it, and change the provided colors.

### Reverse layout

![Hyde with reverse layout](https://f.cloud.github.com/assets/98681/1831230/42b0d3ac-7384-11e3-8d54-2065afd03f9e.png)

Hyde's page orientation can be reversed with a single class.

```html
<body class="layout-reverse">
  ...
</body>
```


## Development

Hyde has two branches, but only one is used for active development.

- `master` for development.  **All pull requests should be submitted against `master`.**
- `gh-pages` for our hosted site, which includes our analytics tracking code. **Please avoid using this branch.**

### Install the requirements

This site is built with Jekyll. On Windows, install Ruby using [RubyInstaller for Windows](https://rubyinstaller.org/) and select the option to run the Ruby MSYS2 development toolchain setup when prompted. Reopen PowerShell after installation, then verify Ruby and RubyGems:

```powershell
ruby -v
gem -v
```

Install Jekyll and Bundler:

```powershell
gem install jekyll bundler
```

### Compile the site

Open PowerShell in the repository directory and generate the static website:

```powershell
cd F:\workspace\SunandanAdhikary.github.io
jekyll build
```

The generated website is written to the `_site` directory. For a clean rebuild, delete `_site` before running the build again.

### Serve the site locally

Start Jekyll's development server:

```powershell
jekyll serve
```

Open <http://127.0.0.1:4000/> in a browser. Jekyll watches the project files and rebuilds them when you save changes. To stop the server, press `Ctrl+C` in PowerShell.

You can also enable live reload where supported:

```powershell
jekyll serve --livereload
```

### Commit and publish website changes

Before committing, stop the local server and verify that the build succeeds:

```powershell
jekyll build
git status
```

Do not commit the generated `_site` directory unless the repository's publishing workflow explicitly requires it. GitHub Pages builds and publishes the Jekyll source directly.

Stage and commit your source changes:

```powershell
git add .
git commit -m "Update website"
```

Push the commit to the active development branch:

```powershell
git push origin master
```

GitHub Pages will rebuild the site after the push. The published changes will then be available at <https://sunandanadhikary.github.io/>.


## Author

**Mark Otto**
- <https://github.com/mdo>
- <https://twitter.com/mdo>


## License

Open sourced under the [MIT license](LICENSE.md).

<3
