# Academic portfolio of Md. Raihanul Haque

A static website: no build step and no dependencies. GitHub Pages serves it from the root of the `main` branch.

| To change | Edit |
| --- | --- |
| Any text, paper or project | `index.html` |
| The CV | `assets/Md-Raihanul-Haque-CV.pdf` |
| The portrait | `assets/raihanul-haque.jpg` |
| News covers | `assets/press/` |
| Gallery photos | `assets/gallery/`, then the matching `<a class="ph fr">` in `index.html`. The frames move on by themselves |
| First pages of papers | `assets/papers/` |
| Certificates | `assets/certificates/`, shown on the Experience certificates page. School and degree certificates are left out on purpose |
| Project pictures | `assets/projects/` |
| The cover photo | `assets/cover-fuji.jpg` |
| Logos and playlist pictures | `assets/logos/`, `assets/playlists/` |
| CV pages shown in the browser | `assets/cv/`. Export the PDF pages again when the CV changes |
| Video thumbnails | `assets/videos/`, named by YouTube video ID |

To add a paper, copy an `<li>` in the Publications section. Set `data-area` to `dl`, `sb` or `ml`, and `data-first` to `1` if you are first author. Then update the totals on the Home and Publications pages.

Both contact forms send through FormSubmit to the address in `data-to` on each `<form>`. FormSubmit emails each address once to confirm it, the first time someone sends a message from the live site.

The figures from YouTube and Google Scholar are typed in by hand, with the date they were read.

The viewer box on Home uses the free Abacus service (abacus.jasoncameron.dev), namespace `shuvoahmed29.github.io`: counters `viewers`, `male`, `female` and `c-XX` for each country. Each browser is counted once. The box stays hidden until 100 viewers (`SHOW` in the script). Country comes from the device time zone. Male and female are what visitors choose themselves. If the service does not answer, the box is hidden.
