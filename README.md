# Arjan Phagura · Portfolio

My developer portfolio, live at **[arjan-phagura.vercel.app](https://arjan-phagura.vercel.app)**.

I'm a Year 11 student from Kent, looking for a Level 3 software development apprenticeship from September 2027.

## What's in it

- **Dot-matrix intro.** My name is drawn from hundreds of red dots on a canvas. They burst in, move away from your mouse and scatter as you scroll.
- **Gothic dot backgrounds.** A castle picture redrawn as faint white dots behind the name, and rose windows and arches drawn in code down the rest of the page.
- **Interactive ReviewGateway demo.** A scroll-driven phone mock-up that shows how my review platform works: tap the card, rate the visit, good reviews go to Google, bad ones go privately to the owner.
- **Scroll animations.** A word-by-word statement reveal, a horizontal project gallery, a focus-blur list and animated grade bars.
- **Works everywhere.** Responsive down to phone size and respects "reduce motion" settings.

## How it's built

- One `index.html` file with plain HTML, CSS and JavaScript. No frameworks or libraries.
- Animations use the Canvas 2D API and `requestAnimationFrame`.
- The font (Plus Jakarta Sans) is stored in the project, so the page makes no outside requests.
- Built with Claude Code and hosted on Vercel.

## Run it locally

```
python -m http.server 5180
```

Then open http://localhost:5180.
