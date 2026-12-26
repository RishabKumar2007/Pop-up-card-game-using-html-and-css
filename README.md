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
