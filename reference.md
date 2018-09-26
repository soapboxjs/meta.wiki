Following are each different ways of assimilating **`soapboxjs`** as a software. Together, they should give a complete understanding of [5W1H](https://en.wikipedia.org/wiki/Five_Ws) of the framework.

## File & folder structure
```
<blog instance>
│
├── soapbox/*       # scripts, utilities & tools
│
├── corpus          # lowest level of (user) contents
│   ├── app/                  # web-app shell, without layout
│   ├── assets/               # static files, served as is
│   ├── data/**/*.md          # markdown files with frontmatter
│   ├── theme/                # cosmetic layer of app-shell
│   ├── soapbox.json          # application level config file
│   └── package.json          # application level manifest file
│
├── stage           # intermediate contents baked from ./corpus
│   ├── index.html            # themed landing page  (no data)
│   ├── posts.html            # themed post template (no data)
│   ├── pages.html            # themed post template (no data)
│   ├── ──────────
│   ├── app.js                # compiled & merged app logic
│   ├── app.css               # compiled & merged app style
│   ├── ──────────
│   ├── data/**/*.json        # JSONs created from *.md files
│   ├── assets/               # static files, served as is
│   ├── ──────────
│   ├── soapbox.json          # application level config file
│   └── package.json          # application level manifest file
│
├── dist            # final contents, produced from ./stage
│   ├── index.html            # landing page
│   ├── app.js                # minified app logic
│   ├── app.css               # minified app style
│   ├── <static>              # assets copied to doc-root
│   ├── [postName/index.html] # generated individual posts
│   ├── [pageName/index.html] # generated individual pages
│   └── data/**/*.json        # JSONs for partial fetching
│
├── soapbox.json    # framework level config file
│
└── package.json    # framework level manifest file
```


## Components & assembly
...

## Configuration & defaults
...

## Tooling & rigging
...