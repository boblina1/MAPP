# MAPP Application Components

This folder contains the complete HTML/CSS structural breakdown for the MAPP application, derived directly from the digitized wireframes.

## Folder Structure

* `README.md`: These instructions.
* `index.html`: Contains the single-page HTML structure for all six screens. Each screen is contained within a `div` with a specific class (e.g., `screen-frame screen-intro`).
* `style.css`: Contains all CSS styles.
    * Starts with global variables (colors, borders, typography).
    * Includes CSS for shared components (screen frame, bottom nav, search bar).
    * Followed by specific CSS for each individual screen to ensure precise representation.
* `assets/`: This folder must be created and populated with the SVG icon files and illustrations listed in the main description before running the `index.html` file.

## Goal

The contents of this folder are designed to be uploaded directly into Cursor. Cursor can then use these precise HTML and CSS definitions as a foundational 'kit of parts' to build the application's actual UI components, removing the need for creative interpretation and ensuring an accurate representation of the original design.