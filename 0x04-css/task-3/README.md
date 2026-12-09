# Task 3: Typography and Styling Architecture

## 1. Why is a token named `--color-primary` instead of `--blue`?

A token is named `--color-primary` because it describes the colour's design purpose rather than its current visual value, making it easier to change the brand colour consistently.

## 2. Why use classes instead of IDs for styling?

Classes are reusable across multiple HTML elements, while IDs should uniquely identify an element, so classes make CSS easier to maintain and reuse.

## 3. CSS Architecture

The stylesheet is organised into three files:

- `tokens.css`: Defines the seven design tokens for colours, spacing and border radius.
- `base.css`: Contains global styles, typography and navigation styles.
- `components.css`: Contains styles for the hero, cards, avatar and specials box.

## 4. Typography

Google Fonts Poppins is loaded with weights 400 and 700. The page uses font size, font weight, line height, letter spacing, text alignment and text transformation to create a consistent typographic style.

## 5. BEM Naming

The page uses the following BEM naming conventions:

- `header` and `header__title`
- `nav` and `nav__link`
- `card`, `card__title` and `card--featured`

This makes the CSS class names more organised, reusable and understandable.
