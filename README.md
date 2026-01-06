# Porsche 911 (992) Magical Color Configurator

A beautiful, mobile-responsive single-page web app that lets you **magically transform** the Porsche 911 (992) between six stunning factory colors with smooth crossfade transitions.

[https://github.com/JawaharCoder/PorscheMagicalColorChanger](https://github.com/JawaharCoder/PorscheMagicalColorChanger)

## Features

- Smooth 4-second color transitions (pure crossfade – no dimming or quality loss)
- Fully responsive design – looks great on mobile, tablet & desktop
- Six iconic Porsche colors:
  - Guards Red
  - Lugano Blue
  - Provence
  - Yellow Metallic / Racing Yellow
  - Carmine Red
  - Blue Metallic (Shark Blue style)
- Round color swatch buttons with hover/touch scaling effect
- Clean dark theme with subtle glow accents

## Demo

![Color transition preview](preview.gif)  
*(replace with actual GIF/video screenshot of the transitions)*

Live demo: [https://jawaharcoder.github.io/PorscheMagicalColorChanger/](https://jawaharcoder.github.io/PorscheMagicalColorChanger/)  
*(or add Netlify/Vercel link once deployed)*

## Technologies

- HTML5
- CSS3 (modern flexbox, clamp(), vmin units, transitions)
- Vanilla JavaScript (no frameworks)

## Project Structure
PorscheMagicalColorChanger/
├── index.html              # Main application
├── guardsred.jpg
├── luganoblue.jpg
├── provence.jpg
├── yellowmetallic.jpg
├── carminered.jpg
├── bluemetallic.jpg
├── guardsred_color.jpg     # Small swatch for button
├── luganoblue_color.jpg
├── provence_color.jpg
├── yellowmetallic_color.jpg
├── carminered_color.jpg
├── bluemetallic_color.jpg
├── README.md
└── LICENSE


**Important:** All `.jpg` files must be placed in the same folder as `index.html`

## How to Use

1. Clone the repository
2. Place all required image files in the root directory
3. Open `index.html` in any modern browser
4. Tap/click color swatches to enjoy the magic ✨

## Customization

Want to add more colors? It's easy:

1. Add new `<div class="car-layer" ...>` with your color
2. Add corresponding button in `.controls`
3. Make sure to include both full view and small swatch images

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Porsche AG – for creating the most beautiful sports car in the world
- All car photography enthusiasts who share high-quality reference images

Made with ❤️ for Porsche lovers & web tinkerers


Happy shifting colors! 🏎️✨
