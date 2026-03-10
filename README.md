# skills.sh repo

This repository is structured for publishing Agent Skills / skills.sh-compatible skills on GitHub.

## Included skill

- `ppt-audio-to-video`

## Install from GitHub

Replace `<owner>/<repo>` with the final GitHub repository path:

```bash
npx skills add https://github.com/<owner>/<repo> --skill ppt-audio-to-video
```

## Repository layout

```text
.
├── README.md
└── skills/
    └── ppt-audio-to-video/
        ├── SKILL.md
        └── scripts/
```

The skill itself uses only relative script paths, so it is safe to publish without machine-specific absolute paths.
