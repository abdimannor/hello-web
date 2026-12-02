# Hello Web

My first HTML page from 2023 looks fine on screen, but a screen reader announces its kitten as "bild, inget namn" and finds headings that jump from h1 to h3 to h5. After this lesson you can explain why a page that looks right can still read wrong, and fix this one in three edits.

Lesson 1 of 4 in Webbkursen, a short web course built from my first coursework pages. Live: [hello-web-kappa.vercel.app](https://hello-web-kappa.vercel.app/) · Svenska: [README.sv.md](README.sv.md)

## Two trees behind every page

The browser parses the source into a DOM tree. From that tree it builds a second one, the accessibility tree, in which every node has a role and a name. A screen reader reads the second tree, not the pixels. Heading levels become an outline you can jump through, `<main>` becomes a landmark, and an image's `alt` becomes its name. CSS changes none of it: an `<h5>` set in a large font is still a level 5 heading.

The 2023 page was written for the eye. Each Swedish line describes the element it sits in: a large heading, body text, a red line, a medium heading, a link to Aftonbladet, a small centred heading and a kitten beside a line in Comic Sans. The heading levels were chosen by size, the centring came from `<center>`, and the image had no `alt`. To a screen reader that means an outline with two skipped levels, no landmarks and an image without a name. The lesson is built on that gap between what the page shows and what it says.

## What the page asks of you

"Laga min första sida" puts the 2023 source in an editor beside a live preview. Three checks run as you type:

1. Heading order. The first heading is an `h1`, and no heading goes more than one level deeper than the one before it.
2. Alt text. Every image has an `alt` of at least three characters.
3. No `<center>`. The tag is gone and `text-align: center` appears somewhere in the source.

When all three pass, the course bar marks the lesson as done. "Börja om" puts the original back.

Two parts of the page prepare you for it. "Då och nu" stacks the 2023 page and today's version under a slider, next to the old source and the five changes that separate them. The anatomy page (`anatomi.html`) shows the 2023 source as four layers computed from the code: the DOM tree, the heading outline with the skipped levels marked, the landmarks, and the accessibility tree read out in the order a screen reader would take. A toggle switches to a semantic version of the same text, and every layer changes with it.

## How it is built

Plain HTML, CSS and JavaScript, with no build step and no framework.

- `index.html` is the lesson. `original.html` is the 2023 text rebuilt with semantic markup and one stylesheet (`style.css`), and the lesson shows it in a frame.
- `lab.js` keeps the 2023 source verbatim as a string and runs the then-and-now comparison. `challenge.js` parses your edits with `DOMParser`, runs the three checks and renders the preview in a sandboxed iframe.
- `anatomy.js` parses both versions and computes roles and names for the elements that occur on these two pages, following [HTML-AAM](https://www.w3.org/TR/html-aam-1.0/) and [accname 1.2](https://www.w3.org/TR/accname-1.2/). It models those elements only, and the spoken lines are approximate, since VoiceOver, NVDA and JAWS phrase things differently.
- `course.css` and `course.js` draw the course bar, the link to the next lesson and the motion button. The two files are byte-identical in all four lessons. Progress is stored in `localStorage`, which belongs to one site, so the course links carry it to the other lessons as `#done=1,2`. Motion is on by default; the pause button turns it off and the choice is remembered.

The site is hosted on Vercel, and every push to `master` redeploys it.

## Run and test

```
git clone https://github.com/abdimannor/hello-web.git
cd hello-web
python3 -m http.server 8751
```

Then open http://127.0.0.1:8751/.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

The Playwright suite runs in Chromium, Firefox and WebKit and starts its own server on port 8751. `npx playwright test --project=chromium` runs it in one browser. It fails on console errors and failed requests, runs axe-core on every page and on the semantic view of the anatomy page, checks the outline, landmarks and image names in both anatomy versions, confirms that the 2023 source on the anatomy page is the one in `lab.js`, tests the motion button with reduced motion requested, and compares `course.css` and `course.js` with the hashes in `tests/course.sha256`. CI runs the same suite (`.github/workflows/test.yml`) and an HTML parse and local-link check (`check.yml`).

## The course

1. Hello Web: what an element means, apart from how it looks (this lesson)
2. [Tech World](https://github.com/abdimannor/tech-world): one external stylesheet, and why a class beats an element selector ([live](https://tech-world-zeta.vercel.app/))
3. [Link Lab](https://github.com/abdimannor/link-lab): the states of a link, and why their order decides the colour ([live](https://link-lab-flax.vercel.app/))
4. [Dress Code](https://github.com/abdimannor/dress-code): external, internal and inline CSS, and which rule wins the cascade ([live](https://dress-code-bay.vercel.app/))

Next lesson: [2, Tech World](https://github.com/abdimannor/tech-world).

## License

MIT, see [LICENSE](LICENSE).
