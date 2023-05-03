If your diagram called **networking-vpn**, the structure of github repository used as template should be:

```
├── diagrams
│   └── networking_vpn
│       ├── data.yaml
│       ├── dist
│       │   ├── data.yaml
│       │   └── render.js
│       ├── readme.md
│       └── render.js
```

According to [this](https://stackoverflow.com/a/68954721/3957754) the content in [jsdelivr](https://www.jsdelivr.com/?docs=gh) is loaded only the first time, so I advice to test locally before push it and use git tags.