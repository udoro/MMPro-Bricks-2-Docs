# DWC Header

The header itself. It goes at the top level of a header template, one per template. It holds a **DWC Menu Row** and, if you like, **DWC Header Rows** above or below it.

Sticky, overlay and Liquid Glass are set here. See [Sticky & Overlay Header](../sticky-and-overlay.md).

## Settings

<!-- settings:start -->
### Header

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `var(--white, #fff)` |  |
| **Blur** size field | `10px` | Blurs the page behind a see-through header. |
| **Inline Padding** size field | `16px` |  |
| **Block Padding** size field | `8px` |  |
| **Min Height** size field | `0px` |  |

### Sticky

Bricks' own sticky header settings (Settings > Template Settings > Header) are not used with a DWC Header.

| Setting | Default | What it does |
| --- | --- | --- |
| **Sticky Header** toggle | Off | The header stays at the top while the page scrolls. |
| **Scroll Down Visibility** dropdown | Keep All Rows | Header rows that hide while scrolling down. Options: Keep All Rows, Hide Row 1, Hide Row 2, Hide Row 3, Show only Row 1, Show only Row 2, Show only Row 3, Hide All Rows. Shows when **Sticky Header** is on. |
| **Scroll Up Visibility** dropdown | Stay Hidden | Stay Hidden: back at the top of the page. Show All Rows: back on scroll up. Options: Stay Hidden, Show All Rows, Show Row 1, Show Row 2, Show Row 3. Shows when **Sticky Header** is on. |
| **Scroll Visibility Distance** size field | `200px` | How far the page scrolls before rows hide or show. Shows when **Sticky Header** is on. |

**Style**

| Setting | Default | What it does |
| --- | --- | --- |
| **Sticky Background** color picker | Background | Once the page has scrolled. |
| **Scroll Margin** size field | The header height | Space above a section when a link like `#about` scrolls to it. |
| **Special Sticky/Overlay Styles** toggle | Off | Different colors before and after scrolling. Adds five **State** groups to the panel. Shows when **Sticky Header** is on. |

### State: Before Scrolling

Shows when **Sticky > Special Sticky/Overlay Styles** is on.

At the top of the page. Empty: the normal color.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Normal color | Every header row. |
| **Text Color** color picker | Normal color | Text in the header rows, for example a utility bar. |
| **Menu Item Color** color picker | Normal color | Top-level menu items. |
| **Menu Item Hover Color** color picker | Normal color |  |
| **SVG Color** color picker | Normal color | SVG icons in the header. Not the logo, the dropdown arrows or what's inside dropdowns. |
| **Logo Color** color picker | Normal color | Text and SVG logos. Image logos keep their colors. |
| **Toggle Color** color picker | Normal color | The mobile toggle and its label. |

### State: Before Scrolling, Menu Open

Shows when **Sticky > Special Sticky/Overlay Styles** is on.

At the top of the page, while a dropdown is open or an item is hovered. Desktop only.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Normal color | Every header row. |
| **Text Color** color picker | Normal color | Text in the header rows, for example a utility bar. |
| **Menu Item Color** color picker | Normal color | Top-level menu items. |
| **Menu Item Hover Color** color picker | Normal color |  |
| **SVG Color** color picker | Normal color | SVG icons in the header. Not the logo, the dropdown arrows or what's inside dropdowns. |
| **Logo Color** color picker | Normal color | Text and SVG logos. Image logos keep their colors. |
| **Toggle Color** color picker | Normal color | The mobile toggle and its label. |

### State: After Scrolling

Shows when **Sticky > Special Sticky/Overlay Styles** is on.

Once the page has scrolled.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Normal color | Every header row. |
| **Text Color** color picker | Normal color | Text in the header rows, for example a utility bar. |
| **Menu Item Color** color picker | Normal color | Top-level menu items. |
| **Menu Item Hover Color** color picker | Normal color |  |
| **SVG Color** color picker | Normal color | SVG icons in the header. Not the logo, the dropdown arrows or what's inside dropdowns. |
| **Logo Color** color picker | Normal color | Text and SVG logos. Image logos keep their colors. |
| **Toggle Color** color picker | Normal color | The mobile toggle and its label. |

### State: After Scrolling, Menu Open

Shows when **Sticky > Special Sticky/Overlay Styles** is on.

Once the page has scrolled, while a dropdown is open or an item is hovered. Desktop only.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Normal color | Every header row. |
| **Text Color** color picker | Normal color | Text in the header rows, for example a utility bar. |
| **Menu Item Color** color picker | Normal color | Top-level menu items. |
| **Menu Item Hover Color** color picker | Normal color |  |
| **SVG Color** color picker | Normal color | SVG icons in the header. Not the logo, the dropdown arrows or what's inside dropdowns. |
| **Logo Color** color picker | Normal color | Text and SVG logos. Image logos keep their colors. |
| **Toggle Color** color picker | Normal color | The mobile toggle and its label. |

### State: Mobile Menu Open

Shows when **Sticky > Special Sticky/Overlay Styles** is on.

While the mobile menu is open.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Normal color | Every header row. |
| **Text Color** color picker | Normal color | Text in the header rows, for example a utility bar. |
| **SVG Color** color picker | Normal color | SVG icons in the header. Not the logo, the dropdown arrows or what's inside dropdowns. |
| **Logo Color** color picker | Normal color | Text and SVG logos. Image logos keep their colors. |
| **Toggle Color** color picker | Normal color | The mobile toggle and its label. |

### Overlay

Used when Overlay Header or Overlay Header Mobile is on.

| Setting | Default | What it does |
| --- | --- | --- |
| **Overlay Header** toggle | Off | The header floats over the first section. |
| **Overlay Header Mobile** toggle | Off | The same on mobile. |
| **See-Through on Mobile** dropdown | On | Off: every row turns solid when the menu slides in from the top. Shows when **Overlay Header Mobile** is on. |
| **Offset Section Padding** toggle | Off | Pads the first section so the header doesn't cover it. One page can turn it off in its Page settings. |

**Style**

| Setting | Default | What it does |
| --- | --- | --- |
| **All Rows** toggle | Off | Every row gets the overlay look, not only the menu row. |
| **Space Between Rows** size field | `0px` |  |
| **Merge Rows** toggle | Off | The rows become one card. Needs All Rows and no space between rows. Shows when **All Rows** is on and **Space Between Rows** is empty or 0. |
| **Width** size field | `100%` |  |
| **Background** color picker | Header > Background | Before scrolling. |
| **Active Background** color picker | Header > Background | While a dropdown is open or an item is hovered. |
| **Radius** size field | `0px` |  |
| **Remove Top Radius** toggle | Off | Square top corners. |
| **Inset Inline** size field | `0px` | Space to the left and right screen edges. |
| **Inset Block Start** size field | `0px` | Space to the top of the screen. |
| **Shadow** shadow field | None | With Liquid Glass on, the glass shadow replaces it. |
| **Section Offset Padding** size field | `165px` | Padding added to the first section. Shows when **Offset Section Padding** is on. |

### Liquid Glass

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | Bends and refracts the page behind the header. Replaces Blur. |
| **Distortion** number field | `50` | Higher: stronger bending. From 20 to 80. Shows when **Enable** is on. |
| **Surface Depth** number field | `5` | Rainbow edges. Higher: more color. From 0 to 30. Shows when **Enable** is on. |
| **Shininess** number field | `7` | Lower: sharper. Higher: softer, frosted. From 0 to 30. Shows when **Enable** is on. |
| **Saturate** number field | `1.4` | 0 is gray, 1 is unchanged. From 0 to 3. Shows when **Enable** is on. |
| **Border Width** size field | `1px` | Shows when **Enable** is on. |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. Shows when **Enable** is on. |
| **Border Color** color picker | `rgba(255, 255, 255, 0.3)` | Shows when **Enable** is on. |
| **Shadow** text field | A soft inner glow and drop shadow | A CSS box-shadow value, or none. Replaces the Overlay Shadow. Shows when **Enable** is on. |

### Builder

| Setting | Default | What it does |
| --- | --- | --- |
| **Demo Content** toggle | Off | A demo page behind the header, to preview sticky, overlay and glass. Builder only, no effect on the live site. |
| **Dark Mode** toggle | Off | Dark canvas, so white items and logos are easy to see. Builder only, no effect on the live site. |
<!-- settings:end -->
