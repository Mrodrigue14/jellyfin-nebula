# Nebula for Jellyfin (fork)

A dark, rounded CSS theme for the Jellyfin web client. This repository is a fork of [nemesbak/jellyfin-nebula](https://github.com/nemesbak/jellyfin-nebula) with contrast fixes, calmer motion, and a few pages handed back to stock Jellyfin.

![Home page with Nebula](screenshots/inicio.jpg)

<sub>Screenshots come from the upstream project. A few details differ in this fork (see below).</sub>

## What this fork changes

Compared with upstream Nebula, this fork:

- **Fixes button contrast and spacing on cards.** The play button on a card used to render dark on dark. The three round action buttons in the corner (watched, favorite, more) now sit fully inside the card with even gaps.
- **Restyles the Media Bar plugin buttons** (from Jellyfin Enhanced). Play is a white pill and the info and favorite buttons are dark glass circles, all the same height. The favorite icon was white on white before.
- **Shows text titles instead of logos** on item pages, for every user. On an episode page, the series name is a link again, so you can jump back to all seasons.
- **Removes the duplicate "Watched" badge** on watched episodes. The green check icon stays.
- **Keeps motion for interactions only.** Pages, backdrops and posters appear at once instead of fading in from black. Jellyfin leaves the view empty for about 100 ms between pages, and a fade on top of that read as a flash. Hover, press, menus and dialogs still animate, with one set of short durations (150 ms hover, 140 ms press, 200 ms state changes). On touch screens a tap no longer leaves a card or button stuck in its hover state.
- **Leaves some pages exactly as stock Jellyfin.** The theme does not touch the video player, the menus opened during playback (subtitles, audio, quality), the login page, or the user settings pages (profile, display, home, playback, subtitles, controls, Quick Connect). Every theme rule carries an exclusion for these pages, and they also get Jellyfin's own font back.

The carousel script (`nebula-home.js`), the installer and the Emby files are unchanged from upstream.

## Install

You need an administrator account.

1. In Jellyfin, open **Dashboard > Branding**.
2. Paste this line at the top of **Custom CSS code**:

   ```css
   @import url('https://cdn.jsdelivr.net/gh/Mrodrigue14/jellyfin-nebula@main/nebula.css');
   ```

3. Save, then reload with Ctrl+F5 (Cmd+Shift+R on a Mac). On a phone, close the app and open it again.

The theme applies to every user. To remove it, delete the line and save.

jsDelivr caches `@main` for a while, so a new commit can take some time to show up. To get a specific version right away, replace `@main` with a commit hash, for example `@305d951`.

## Options

Each option is one more `@import` line, pasted below the theme line. Option file names are in Spanish, as in upstream.

| Option | File |
|---|---|
| Accent color (pick one) | `opciones/acento-blanco.css`, `acento-coral.css`, `acento-esmeralda.css`, `acento-oceano.css`, `acento-rosa.css`, `acento-oro.css` |
| Minimal top bar (logo, search, user) | `opciones/cabecera-minima.css` |
| Hide libraries in the top bar | `opciones/ocultar-bibliotecas-cabecera.css` |
| Hide Favorites in the top bar | `opciones/ocultar-favoritos-cabecera.css` |
| Hide the "More" menu | `opciones/ocultar-menu-mas.css` |
| Centered title and year on cards | `opciones/tarjetas-texto-centrado.css` |
| Hide the home carousel | `opciones/sin-carrusel.css` |
| Turn off all animations | `opciones/sin-animaciones.css` |

`opciones/titulo-en-texto.css` is still in the repository, but this fork already shows text titles, so you don't need it.

Example with a white accent and centered card text:

```css
@import url('https://cdn.jsdelivr.net/gh/Mrodrigue14/jellyfin-nebula@main/nebula.css');
@import url('https://cdn.jsdelivr.net/gh/Mrodrigue14/jellyfin-nebula@main/opciones/acento-blanco.css');
@import url('https://cdn.jsdelivr.net/gh/Mrodrigue14/jellyfin-nebula@main/opciones/tarjetas-texto-centrado.css');
```

`@import` lines must come before any other CSS in the box.

<details>
<summary>Custom accent color</summary>

Paste this below the theme line and change the values (each color as hex and as R,G,B):

```css
:root {
  --nb-a1: #ff6b6b; --nb-a1-rgb: 255,107,107;
  --nb-a2: #ffa94d; --nb-a2-rgb: 255,169,77;
  --nb-on-accent: #fff; /* use #111 if your colors are light */
}
```
</details>

## Where it works

The theme applies wherever Jellyfin's web client runs: desktop and mobile browsers, Jellyfin Media Player, and the official Android app. Native apps such as Android TV, Swiftfin and Findroid don't load custom CSS.

The page exclusions rely on the CSS `:where()` selector, and the playback and settings menus also use `:has()`. Browsers too old for `:where()` (Chrome before 88, Safari before 14, Firefox before 78) drop the affected rules and show mostly stock Jellyfin. Some older smart TV browsers fall in that group.

Like upstream, the theme targets Jellyfin 12. This fork is not tested on Emby.

## Featured carousel and installer

The home carousel needs a small JavaScript file injected into Jellyfin, because custom CSS can't add new elements. That part is unchanged from upstream: follow the [carousel instructions in the upstream README](https://github.com/nemesbak/jellyfin-nebula#-featured-carousel-optional). Its installer downloads files from the upstream repository. If you give it an API key, it pastes the upstream theme line, so replace that line with the one above afterwards.

## Emby

The `emby/` folder is untouched upstream code. For Emby, use the [upstream project](https://github.com/nemesbak/jellyfin-nebula#-nebula-for-emby).

## Credits

Nebula is by [nemesbak](https://github.com/nemesbak). This fork keeps the original [MIT license](LICENSE).
