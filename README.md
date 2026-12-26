# Pop-up-card-game-using-html-and-css
just a simple css and html project using z index, external css and the hover function.
# Pokémon Popup Cards

A minimal HTML and CSS project displaying four fanned-out Pokémon cards (Venusaur, Blastoise, Charizard, and Pikachu) centered in the viewport. Hovering over any card brings it to the front of the stack using CSS positioning, transforms, and `z-index` layering without JavaScript.

## Features

- Pure HTML and CSS with no JavaScript or external libraries
- Fanned card layout rotated in `9deg` increments (`9deg` to `36deg`)
- Hover interaction that raises the hovered card's `z-index` above the stack
- Full-bleed card artwork using `object-fit: cover`, `overflow: hidden`, and rounded borders (`border-radius: 5%`)

## Project Structure

```text
.
├── popup_cards.html
├── popup_cards.css
└── README.md
```

## Card Configuration

| Card ID | Pokémon | Rotation | Default `z-index` | Hover `z-index` |
| --- | --- | --- | --- | --- |
| `#card1` | Venusaur | `9deg` | `1` | `6` |
| `#card2` | Blastoise | `18deg` | `2` | `6` |
| `#card3` | Charizard | `27deg` | `3` | `7` |
| `#card4` | Pikachu | `36deg` | `4` | `6` |

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `popup_cards.html` in a web browser.

## Customization

- **Card images:** Replace the `src` and `alt` attributes inside `#card1`–`#card4` in `popup_cards.html`.
- **Background image:** Replace the `background` URL on the `<body>` tag in `popup_cards.html`.
- **Card size and corners:** Edit `width`, `height`, and `border-radius` on `.card` in `popup_cards.css`.
- **Rotation and stacking:** Adjust the `rotate(...)` values, default `z-index`, and `:hover` `z-index` rules on `#card1`–`#card4` in `popup_cards.css`.
- **Adding cards:** Add another `.card` `<div>` in `popup_cards.html` with a new ID and corresponding rotation, `z-index`, and `:hover` rules in `popup_cards.css`.
