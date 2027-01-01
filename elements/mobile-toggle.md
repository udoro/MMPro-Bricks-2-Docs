# DWC Mobile Toggle

The menu button that opens the mobile menu. It goes in the **DWC Menu Row**. It shows when the menu is the mobile menu.

See [Mobile Menu](../mobile-menu.md#the-menu-button).

## Settings

<!-- settings:start -->
### At the top of the panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Hamburger Icon** dropdown | Classic | Options: Classic, Two-line squeeze, Two-line spin, Two-line collapse, Three-line spin, Three-line collapse, Three-line arrow. |
| **Toggle Style** dropdown | Classic | Techno: lines of different lengths. Options: Classic, Techno. Shows when **Hamburger Icon** is **Classic**. |
| **Size** size field | `35px` |  |
| **Color** color picker | `var(--black, #000)` |  |

### Icon

| Setting | Default | What it does |
| --- | --- | --- |
| **Equalize Toggle Lines** toggle | Off | All three lines have the same length. Shows when **Hamburger Icon** is **Classic** and **Toggle Style** is **Classic**. |
| **Flip** toggle | Off | Mirrors the icon and moves the label to the other side. |

**Style**

| Setting | Default | What it does |
| --- | --- | --- |
| **Hover Color** color picker | `var(--primary, crimson)` |  |

### Pill

| Setting | Default | What it does |
| --- | --- | --- |
| **Pill Shape** toggle | Off | Puts the icon on a pill or circle. |
| **Border Width** size field | `1px` | Shows when **Pill Shape** is on. |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. Shows when **Pill Shape** is on. |
| **Border Color** color picker | `rgb(0 0 0 / 21%)` | Shows when **Pill Shape** is on. |
| **Background** color picker | `rgb(236 236 236)` | Shows when **Pill Shape** is on. |
| **Inline Padding** size field | `12px` | Shows when **Pill Shape** is on. |
| **Block Padding** size field | `9.6px` | Shows when **Pill Shape** is on. |
| **Radius** size field | `50vw` | Shows when **Pill Shape** is on. |
| **Aspect Ratio** text field | Automatic | 1 is square, 2 is wide. Shows when **Pill Shape** is on. |
| **Icon Size** size field | `16px` | Shows when **Pill Shape** is on. |

### Label

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | Text next to the icon. |
| **Open Text** text field | `Menu` | While the menu is closed. Shows when **Enable** is on. |
| **Close Text** text field | `Close` | While the menu is open. Same as Open Text: the label never changes. Shows when **Enable** is on. |
| **Fit Label To Text** dropdown | On | The label resizes with its text. Shows when **Enable** is on. |

**Style**

Shows when **Enable** is on.

| Setting | Default | What it does |
| --- | --- | --- |
| **Font Size** size field | `16px` |  |
| **Color** color picker | `#000` |  |
| **Gap** size field | `8px` |  |

### Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Target Nav** text field | The DWC Nav on the page | A selector, when the page has more than one menu. |
| **Aria Label** text field | `Open Menu` |  |
| **Always Visible** toggle | Off | Also on desktop, and above a fullscreen menu. |
<!-- settings:end -->
