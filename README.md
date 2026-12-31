# AIOStreams Netflix Theme

An original Netflix-style custom CSS theme for the AIOStreams web app:
`#141414` canvas, `#e50914` red, gradient top bar, rounded hero with
white Play / grey More Info buttons, green match-style scores, card
zoom with red glow, hover preview popup, thin red continue-watching
bars, a minimal player with a red timeline and unboxed subtitles.
No external fonts or images, so it stays light on a TV box.

## Use it

In AIOStreams, go to **Settings → Theme → CSS from the community or
an address**, paste this address and press **Add**:

```
https://mbmrana.github.io/aiostreams-netflix-theme/netflix.css
```

Then set, under **Settings → Theme**:

- **Accent:** `#e50914`
- **Background:** `#141414`

## Recommended app settings

- Settings → Browsing → Home → Hero: **Rotates through featured titles**
- Settings → Browsing → Posters and grids → Preview the card you rest
  on: **On**; Under posters: **Nothing**
- Settings → Browsing → Episodes → Episode layout: **List**
- Settings → Interface → Navigation → On wide screens: **Top tabs**;
  Top bar: **Fade** (or Bar); Tab names: **Shown**

## Tune it

Your own **Custom CSS** box layers on top of this theme, so you can
override the variables at the top of `netflix.css`, for example:

```css
:root {
  --nf-card-radius: 0.5rem;
}
```

## Rescue

If CSS ever hides the page, open the app once with `?safe` added to
the address (e.g. `https://example.com/web/?safe`) — custom CSS stays
off for that visit. On Apple TV, hold Play/Pause at launch. Subtitles
inside the desktop/Android/iOS/Apple TV apps are drawn by the app
itself: style those under Settings → Subtitles.

Built only on the stable `data-ui` selectors from the official
AIOStreams custom-CSS reference. Unofficial fan theme; not affiliated
with Netflix or AIOStreams.
