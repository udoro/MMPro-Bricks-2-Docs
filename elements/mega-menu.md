# DWC Mega Menu

A menu item that opens a wide panel. It goes inside a **DWC Nav**. Put any Bricks elements in it, or a **DWC Tabbed Nav**.

See [Mega Menus & Dropdowns](../mega-menus-and-dropdowns.md#mega-menus).

## Settings

<!-- settings:start -->
### At the top of the panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Query loop** toggle | Off | Repeats this element for every result. |
| **Query** query field | Empty | Bricks' own query settings. Shows when **Query loop** is on. |
| **Text** text field | `Mega Menu` |  |
| **Link** link field | Empty | The text links to this page. The arrow opens the panel. |
| **Panel Width** text field | As set on the DWC Nav | A size, or a selector to match its width. Full width: `.dwc-header`. |
| **Inner Width** size field | As set on the DWC Nav | Maximum width of the content inside. |
| **Inner Alignment** dropdown | As set on the DWC Nav | Where the content stands in the panel when Inner Width makes it narrower. Options: Left, Center, Right. Shows when **Inner Width** is set. |
| **Content Alignment** dropdown | Header Center | Centered on the header, or lined up with the item. Options: Header Center, Left, Center, Right. |
| **Keep Open** toggle | Off | Keeps this panel open while you style other elements. Builder only, no effect on the live site. |

### General

| Setting | Default | What it does |
| --- | --- | --- |
| **Menu ID** text field | The Text | A fixed name for Open in Menu links, for example `#menu=features`. |
| **Open On** dropdown | Hover or click | Options: Hover or click, Hover, Click. |
| **Visibility** dropdown | Always | Options: Always, Desktop only, Mobile menu only. |

### Panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | As set on the DWC Nav |  |
| **Inline Padding** size field | `0px` |  |
| **Block Padding** size field | `0px` |  |

### Mobile Behaviour

Style it in DWC Nav > Breakout Items.

| Setting | Default | What it does |
| --- | --- | --- |
| **Submenu Reveal (mobile)** dropdown | As set on the DWC Nav | How this submenu opens in the mobile menu. Options: Slide, Accordion. |
| **Breakout** toggle | Off | On mobile, opens from the header instead of inside the mobile menu. |
| **Fill Screen** toggle | Off | The open panel reaches the bottom of the screen. Shows when **Breakout** is on. |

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
