# Brand

| File | Use |
|---|---|
| `myopenfund-logo.svg`, `myopenfund-logo-dark.svg` | Logo, on light and on dark backgrounds |
| `myopenfund-mark.svg`, `myopenfund-favicon.svg` | Symbol alone, normal size and 16 px |
| `myopenfund-avatar.png` | Organisation picture |
| `social-preview.png` | Link preview of each repository, 1280 × 640 |
| `header.png` | Header of the organisation page |
| `reports/` | The three example reports: front page and full page |
| `tokens.json` | Colours and type |

The third pillar stays open and blue: it is the part each user plugs in. Do not fill it, recolour it, stretch the logo or add a shadow. Leave a margin around the logo at least as high as its top bar.

The header draws one dot per dated document of [central-bank-corpus](https://github.com/MyOpenFund/central-bank-corpus) (39,996 at commit `ae204a8`): white for speeches, blue for research, dark blue for policy and reports.

In a README, switch with the reader's theme:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MyOpenFund/.github/main/brand/myopenfund-logo-dark.svg">
  <img alt="MyOpenFund" src="https://raw.githubusercontent.com/MyOpenFund/.github/main/brand/myopenfund-logo.svg" height="48">
</picture>
```
