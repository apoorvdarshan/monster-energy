# Monster Energy landing page

A responsive product page built with HTML, CSS, and vanilla JavaScript. A Monster Energy can sits against animated green flames, with a neon glow on the “Unleash the Beast!” headline.

**[Try the live demo](https://monster-energy.apoorvdarshan.com)** · Hover over the can to tilt it. Click **Buy Now** to make the headline glow for one second. The button is a visual demo and never starts a purchase.

![Animated preview of the Monster Energy landing page with green flames behind the can](https://github.com/user-attachments/assets/9c5eaab4-1252-4f06-9306-57c19ff671b6)

## Run locally

```sh
git clone https://github.com/apoorvdarshan/monster-energy.git
cd monster-energy
```

Open `index.html` directly in a browser. There's no build step. The flames are bundled with the page, but the can image and the Anton font load from Swiggy and Google Fonts, so you'll need an internet connection for the full design.

## Customize the page

| To change | Start here |
| --- | --- |
| Can image, headline, or button text | [index.html](index.html) |
| Can size on short screens, hover effects, or neon glow | [style.css](style.css) |
| Animated background | Replace [greenflame.gif](greenflame.gif) or change the `body` background in the stylesheet. |
| Button behavior or visitor counter | [app.js](app.js) |

**Hosting a fork?** Update or remove `VISITS_URL` and its counter code before publishing. The counter skips local files and localhost, but other HTTPS hosts will still contact the original site's counter. Replace [CNAME](CNAME) with your own domain or remove it if you're using the default GitHub Pages address.

Created by [Apoorv Darshan](https://github.com/apoorvdarshan) · [MIT License](LICENSE). Feedback, forks, and improvements are welcome.
