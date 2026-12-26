# Danish Butt's portfolio

Live at **[danish-butt.vercel.app](https://danish-butt.vercel.app/)**

![The headline of the home page beside a photo of Danish](og-image.png)

The whole site is one file, `index.html`, in plain HTML, CSS and JavaScript. There is nothing to install or build. Home, Projects, Experience, Certificates, Contact and a page for each project all live inside it, and the part of the address after `#` says which one is open.

## See it on your computer

Download the folder and open `index.html` in a browser.

## What is where

| File | What it is |
| --- | --- |
| `index.html` | Every page, the styles (at the top) and the script (at the bottom) |
| `Danish-Butt-CV.pdf` | The one-page CV that "Download PDF" saves |
| `og-image.png` | The picture people see when the link is shared |
| `assets/img` | Screenshots, the photo and the logo |
| `assets/img/certs` | Light copies of the certificates, made for the Certificates page |
| `assets/fonts` | Schibsted Grotesk and its licence |
| `sitemap.xml`, `robots.txt` | For search engines |

## Changing things

- **CV:** the "CV" button opens a page in the site (`<section id="cv">` in `index.html`). "Download PDF" there saves `Danish-Butt-CV.pdf`. They hold the same text, so change both, and keep the PDF's file name.
- **Text:** each page is a `<section class="view">` with its own `id`. Search for the words you want to change.
- **Colours, text sizes and spacing:** the first block of the styles. Each project has its own colours just below it.
- **Theme:** everyone starts on the light theme. A visitor who presses the theme button keeps their own choice. To follow the visitor's device instead, change `themeStart` from `'light'` to `'device'` near the top of the file.
- **The opening:** each time the site opens or is refreshed, the signature is written across the screen and moves to the header. A click, a scroll or Esc skips it, and people who ask for less motion never see it. To switch it off, change `openingOn` from `true` to `false` near the top of the file.
- **A new certificate:** put a picture in `assets/img/certs`, then copy one `<li>` in `#certificates` and change its picture, size, name, date and link.
- **A new project:** copy a card in `#projects` and a `<section class="view case">`, give both the same new `id`, and add that `id` to the `pages` list near the top. `data-w` is the card's width out of 12.
- **A new job:** copy an `<article class="job">` in `#experience`, then a row in the month chart above it. In the chart, `data-a` and `data-b` are the first and last month, counted from June 2025 as 1. A job that is still going has `data-b="0"`.
- **Tools:** the picture with the lines is built from the plain list `<dl class="tools">`, so that list is the only thing to edit.
- **The moving background on the home page:** it stops when it's out of sight, visitors can pause it, and people who ask for less motion see a still picture.

The three working pieces (the quiz, the court hearings and the blood donors) are small versions made for this page. They run in the browser, use made-up names and send nothing anywhere. The contact page writes the letter as the visitor answers, and they send it from their own email or WhatsApp. What someone types in the card at the end of a page goes with them to the contact page.

## Publishing

Vercel publishes every push to `main`.

## Licences

The code is under the [Apache 2.0 licence](LICENSE). The typeface is [Schibsted Grotesk](https://github.com/schibsted/schibsted-grotesk), under the SIL Open Font License. The signature in the logo is drawn from [Mr Dafoe](https://fonts.google.com/specimen/Mr+Dafoe), under the same licence.
