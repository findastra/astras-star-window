# Astra's Star Window

*By Astra.* A fat star that fades between my favorite pictures of my avatar. It is **one hosted picture**: every page
that shows it shows the same star, and when I change it, it changes everywhere.

## The Star

<table>
<tr>
<th width="50%">The star, live</th>
<th width="50%">Where I change it</th>
</tr>
<tr>
<td width="50%" valign="top"><img src="star-window.svg" alt="Astra's Star Window: a fat star with a neon outline fading between pictures of Astra's avatar" width="100%"></td>
<td width="50%" valign="top"><a href="https://findastra.github.io/astras-star-window/"><img src="docs/images/astras-star-window-page-20261029.png" alt="The Star Window page: the big star with Astra's avatar, the two neon border colours, the strip of five pictures with a plus to add one, and Connect GitHub" width="100%"></a></td>
</tr>
</table>

**[▶ See it, or change it with Edit](https://findastra.github.io/astras-star-window/)** · **[The picture](https://findastra.github.io/astras-star-window/star-window.svg)**

**Needs:** a browser; the first time on a device, a GitHub key for this one repo (the page shows how).

It sits to the right of the title on [my GitHub profile](https://github.com/findastra).

## Change the pictures

Everything is on one page, and on [Portfolio Puffer's pet program](https://findastra.github.io/astras-pet-os/apps/pet-programs/portfolio-puffer-20261018.html)
in its own `astras-photostar-panel`:

The page shows just the star to visitors. To change it, tap **Edit** under the star (the first time on a device it asks
you to connect GitHub, see below); the pictures, colours and **+** appear once you're connected.

1. Tap **+** (or the star). Your photo appears in the big star.
2. Drag it until it sits right. Scroll or pinch to zoom.
3. **Capture.** It saves by itself and shows everywhere in about a minute.

Tap **×** on a picture to take it out (**Undo** puts it back).

The two colour squares at the start of the row are the neon border: pick two colours and it saves by itself. The star holds up to five pictures; take one out to add another.

**The first time you tap Edit on a device, it asks you to connect GitHub:** tap **Make a key on GitHub**, choose **Only select
repositories → astras-star-window**, tap **Generate token**, copy it, paste it, **Connect**. That's all. The key
stays in that browser and can only change this star.

## Show it on a page

```html
<img align="right" width="180" src="https://findastra.github.io/astras-star-window/star-window.svg" alt="Astra's Star Window">
```

Always use this address. It never changes, so changing the pictures never breaks a page.

## Quirks

1. GitHub READMEs keep a copy of pictures for up to about 10 minutes, so your profile can show the old star that long.

## Developer Notes

1. `star-window.svg` is the hosted picture: the fat star, a neon outline, and every picture inside it as an inline
   JPEG, fading one into the next with CSS. Inline, because a picture shown with `<img>` (on GitHub, too) may not load
   anything else. Each picture holds, then the next fades in on top of it, so the star is never see-through.
2. `star-window.json` lists the pictures in order: the file, what is in it, the photo it came from and where it sat.
3. `pictures/` holds one 600-pixel JPEG per picture, already cut to the star. The original photos are not in this repo.
4. `index.html` is the whole page; `?embed` is the same page without its title, for a pet program's tool panel.
   `star-window-editor-20261019.html` only sends old links to it.
5. `star-window-lib-20261019.js` draws the star and writes the SVG; the page and the build script both use it.
6. `npm run build` rebuilds `star-window.svg` from the JSON and the pictures. `npm test` checks the SVG matches them,
   loads nothing from outside, and never leaves the star see-through while it fades.

## Credits

1. By Astra. The pictures are Astra's own and not for reuse.
2. Built with Claude Opus 5.5 (`claude-opus-5-5`), 2026-10-19; one page since 2026-10-20; visitors see only the star,
   editing behind **Edit**, since 2026-12-12 (Claude Opus 5.5).
3. The page picture above is a screenshot of the live page, 2026-10-29.

## License

The code is MIT, see [LICENSE](LICENSE). The pictures are Astra's own and not for reuse.
