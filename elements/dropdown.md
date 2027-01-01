# DWC Dropdown

A menu item that opens a list of links. It goes inside a **DWC Nav**, or inside another **DWC Dropdown** for the next level. It holds **DWC Menu Items** and **DWC Dropdowns**.

See [Mega Menus & Dropdowns](../mega-menus-and-dropdowns.md#dropdowns).

## Settings

<!-- settings:start -->
### At the top of the panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Query loop** toggle | Off | Repeats this element for every result. |
| **Query** query field | Empty | Bricks' own query settings. Shows when **Query loop** is on. |
| **Text** text field | `Dropdown` |  |
| **Link** link field | Empty | The text links to this page. The arrow opens the panel. |
| **Panel Width** size field | As set on the DWC Nav |  |
| **Keep Open** toggle | Off | Keeps this panel open while you style other elements. Builder only, no effect on the live site. |

### General

| Setting | Default | What it does |
| --- | --- | --- |
| **Menu ID** text field | The Text | A fixed name for Open in Menu links, for example `#menu=features`. |
| **Open On** dropdown | Hover or click | Options: Hover or click, Hover, Click. |
| **Visibility** dropdown | Always | Options: Always, Desktop only, Mobile menu only. |

### WordPress Menu

| Setting | Default | What it does |
| --- | --- | --- |
| **Use WordPress Menu** toggle | Off | Adds the items of a WordPress menu. |
| **Menu** dropdown | Empty | A menu from **Appearance > Menus**. Sub-menus become dropdowns. Shows when **Use WordPress Menu** is on. |
| **Position** dropdown | Before | Before or after the elements added here. Options: Before, After. Shows when **Use WordPress Menu** is on. |

### Panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Content Alignment** dropdown | Left | Lines the panel up with its item. Options: Left, Center, Right. |
| **Background** color picker | As set on the DWC Nav |  |
| **Inline Padding** size field | As set on the DWC Nav |  |
| **Block Padding** size field | As set on the DWC Nav |  |

### Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Equal Heights** toggle | Off | All nested dropdowns inside get the same height. |
| **Exclude From Equal Height** toggle | Off |  |
| **Parent Relative** toggle | Off | Opens next to its item, not lined up with the menu. |
| **Submenu Reveal (mobile)** dropdown | As set on the DWC Nav | How this submenu opens in the mobile menu. Options: Slide, Accordion. |

### Arrow

| Setting | Default | What it does |
| --- | --- | --- |
| **No Arrow** toggle | Off |  |
| **Custom Arrow Icon** icon picker | A down arrow | Shows when **No Arrow** is off. |

### Appearance

| Setting | Default | What it does |
| --- | --- | --- |
| **Appearance** dropdown | Text | Button: a pill with the text. Icon: a round icon, for example search or cart. Options: Text, Button, Icon. |
| **Stays With** dropdown | Menu Items | For a DWC Nav with CTA buttons and Non-Button Items Alignment: where this item goes when the two stand apart. Options: Menu Items, CTA Buttons. Shows when **Appearance** is not **Text**. |

**Button**

Shows when **Appearance** is **Button**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `var(--black, #000)` |  |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | Background |  |
| **Hover Text Color** color picker | Text Color |  |
| **Radius** size field | `50vw` |  |
| **Inline Padding** size field | `24px` |  |
| **Block Padding** size field | `16px` |  |
| **Width On Mobile** size field | `200px` |  |

**Icon**

Shows when **Appearance** is **Icon**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Icon** icon picker | The Custom Arrow Icon |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Background** color picker | Background |  |
| **Icon Color** color picker | `var(--white, #fff)` |  |
| **Icon Hover Color** color picker | Icon Color |  |
| **Icon Size** size field | `14px` |  |
| **Button Diameter** size field | `45px` |  |
| **Radius** size field | `50vw` |  |
<!-- settings:end -->
