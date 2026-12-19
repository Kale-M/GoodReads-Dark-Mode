# Goodreads Dark Mode

A dark theme for [goodreads.com](https://www.goodreads.com) with jade accents. It covers Goodreads' redesigned pages, such as the book page, as well as the older ones.

[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-347f6c.svg)](https://github.com/Kale-M/GoodReads-Dark-Mode/raw/main/goodreads-dark.user.css)
[![License: MIT](https://img.shields.io/badge/license-MIT-347f6c.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Kale-M/GoodReads-Dark-Mode.svg?color=347f6c)](https://github.com/Kale-M/GoodReads-Dark-Mode/commits/main)

This is a fork of [Goodreads Dark (Jade) theme](https://github.com/obscuredetour/goodreads-dark) by obscure detour, which was last updated in May 2020. Goodreads has rebuilt some of its pages since then, the book page among them, and the original theme only partly reaches those. This fork keeps the original look and extends it to the rebuilt pages.

<!--
## Preview

To show screenshots here, add the three images below to an images/ folder
and remove the comment markers around this section.

![Book page](images/book-page.png)
![Community reviews](images/reviews.png)
![My Books](images/my-books.png)
-->

## What this fork changes

- **Redesigned pages are themed.** On book pages the title and details, buttons, ratings breakdown, review search, shelf cards, header, footer, menus and pop-ups all use the dark palette, and long reviews fade into the page instead of ending in a white block.
- **My Books.** The status and sort bar pinned to the bottom of the list is dark.
- **Clean install and update.** Leftover merge-conflict markers in the file's header are gone.
- **Small fixes** to a few of the original rules.

The original also shipped a greener "OG" variant. This fork has the default variant only.

# Preview

<img width="2560" height="1277" alt="goodreads2" src="https://github.com/user-attachments/assets/c56f6519-0517-47b9-9ef2-24e1f6137205" />
<img width="2560" height="1277" alt="goodreads1" src="https://github.com/user-attachments/assets/d4f2656a-6974-4601-905c-399b2354c34b" />
<img width="2560" height="1277" alt="brave_GWpa7wpPo0" src="https://github.com/user-attachments/assets/a0a90c3c-f2aa-4127-89b9-d60386e9ee72" />




## Install

1. Install the Stylus extension for [Chrome](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/).
2. Open [goodreads-dark.user.css](https://github.com/Kale-M/GoodReads-Dark-Mode/raw/main/goodreads-dark.user.css). Stylus recognises the file and shows an install page.
3. Click **Install style**.

In Stylus the style is listed as "Goodreads dark (Jade) theme".

If you already have the original theme installed, remove or disable it first. Otherwise both apply at once.

**Updates.** Stylus picks up new versions from this repository on its own. To check straight away, use the update check in the Stylus manager.

**Manual install.** Copying the contents of `goodreads-dark.user.css` into a new style in Stylus also works. See the [Stylus UserCSS guide](https://github.com/openstyles/stylus/wiki/UserCSS) for details.

## Customising the colours

Every colour comes from a variable defined at the top of the file.

### Changing the accent

The jade accent is spread over ten variables:

| Variable | Default | Typical use |
|---|---|---|
| `--jade` | `hsl(165, 42%, 35%)` | Main buttons |
| `--elm` | `hsl(169, 51%, 32%)` | Button hover |
| `--neptune` | `hsl(165, 34%, 60%)` | Links, focus rings |
| `--mint-ice` | `hsl(165, 70%, 90%)` | Highlighted links |
| `--robin` | `hsl(166, 18%, 38%)` | Progress bars, header icons |
| `--conch` | `hsl(165, 13%, 65%)` | Secondary buttons and outlines |
| `--green-shadow` | `hsl(165, 25%, 66%)` | Progress bar tracks |
| `--powder-ash` | `hsl(165, 13%, 75%)` | Secondary button hover |
| `--alabaster` | `hsl(168, 15%, 83%)` | Header links and logo |
| `--limestone` | `hsl(168, 15%, 17%)` | Tinted dark surfaces |

To change them without editing the theme, create a second style in Stylus that applies to the domain `goodreads.com` and redefine the variables there. Updates to the theme then leave your colours alone. For example, a blue accent:

```css
:root {
  --jade: hsl(210, 42%, 35%) !important;
  --elm: hsl(210, 51%, 32%) !important;
  --neptune: hsl(210, 34%, 60%) !important;
  --mint-ice: hsl(210, 70%, 90%) !important;
  --robin: hsl(210, 18%, 38%) !important;
  --conch: hsl(210, 13%, 65%) !important;
  --green-shadow: hsl(210, 25%, 66%) !important;
  --powder-ash: hsl(210, 13%, 75%) !important;
  --alabaster: hsl(210, 15%, 83%) !important;
  --limestone: hsl(210, 15%, 17%) !important;
}
```

A few details stay jade whatever you set: shelf checkboxes and tinted icons, which are images, and some translucent hover tints. Rating stars and bars keep Goodreads' orange.

### Changing surfaces, text and borders

These variables decide where the palette is used. Redefine them the same way.

| Variable | Controls | Default |
|---|---|---|
| `--bkg-main` | Page background | `hsl(0, 0%, 13%)` |
| `--bkg-nav` | Header and footer | `hsl(0, 0%, 12%)` |
| `--bkg-card` | Cards, pop-ups | `hsl(0, 1%, 15%)` |
| `--bkg-card-foot` | Card footers, raised panels | `hsl(0, 1%, 17%)` |
| `--bkg-nav-link-hover` | Hover background in menus and on outline buttons | `hsl(0, 1%, 26%)` |
| `--bkg-button`, `--bkg-button-hover` | Main buttons | `--jade`, `--elm` |
| `--txt-main` | Headings and primary text | `hsl(0, 0%, 95%)` |
| `--txt-second` | Body text | `hsl(0, 2%, 91%)` |
| `--txt-grey` | Secondary and meta text | `hsl(0, 0%, 67%)` |
| `--txt-nav-link` | Header links | `--alabaster` |
| `--txt-link`, `--txt-link-bright` | Links | `--neptune`, `--mint-ice` |
| `--border`, `--border-bright` | Dividers and outlines | `hsl(0, 0%, 28%)`, `hsl(0, 0%, 38%)` |

## How it works

Goodreads currently serves two kinds of page, and the theme treats them differently.

- **Older pages**, such as My Books, are styled rule by rule, as in the original theme.
- **Redesigned pages**, such as the book page, take their colours from CSS variables that Goodreads defines itself (`--color-background-…`, `--color-text-…` and so on). The theme points about a hundred of those at its own palette, then patches the few places where Goodreads hard-coded a colour.

When something on a redesigned page looks wrong, the cause is usually one of two things: a colour Goodreads hard-coded, or an element picking up one of the theme's older general rules for links and inputs.

## Known gaps

- The promotional banner above the header is hidden on older pages but still shows on redesigned ones.
- Dialogs on redesigned pages (shelf picker, review filters, rating) follow the palette but have had little testing.
- Older pages rely on rules written between 2018 and 2020. Goodreads may have changed some of those pages since.

## Reporting a problem

Open an [issue](https://github.com/Kale-M/GoodReads-Dark-Mode/issues) with:

1. The address of the page.
2. A screenshot of what looks wrong.
3. The HTML of the affected element, if you can: right-click it, choose **Inspect**, then copy the highlighted element's HTML from the inspector.

Pull requests are welcome. Please use the palette variables instead of new fixed colours, so the customising above keeps working.

## Credits and licence

The original theme, its palette and nearly all of the rules for the older pages are the work of obscure detour: [obscuredetour/goodreads-dark](https://github.com/obscuredetour/goodreads-dark). Their notes credit Fonda Lee's *Jade City* as the inspiration for the colour scheme.

This fork is based on version 1.8.5 of the original. Both are released under the [MIT License](LICENSE).

This project is not affiliated with Goodreads or Amazon.
