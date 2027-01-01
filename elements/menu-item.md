# DWC Menu Item

A link in the menu. It goes inside a **DWC Nav** or a **DWC Dropdown**.

To build an item from your own elements, turn on **Custom Link Content**. See [Building the Header](../building-the-header.md#menu-items).

## Settings

<!-- settings:start -->
### At the top of the panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Query loop** toggle | Off | Repeats this element for every result. |
| **Query** query field | Empty | Bricks' own query settings. Shows when **Query loop** is on. |
| **Text** text field | `Link Item` | Shows when **Custom Link Content** is off. |
| **Link** link field | `#` | Shows when **Custom Link Content** is off. |
| **Custom Link Content** toggle | Off | Shows the elements you add inside instead of Text and Link. |
| **Link Class** text field | Empty | An extra CSS class on the link. Shows when **Custom Link Content** is off. |
| **Visibility** dropdown | Always | Options: Always, Desktop only, Mobile menu only. |

### Item

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | As set on the DWC Nav |  |
| **Hover Color** color picker | As set on the DWC Nav |  |
| **Background** color picker | As set on the DWC Nav |  |
| **Hover Background** color picker | As set on the DWC Nav |  |

### Badge

| Setting | Default | What it does |
| --- | --- | --- |
| **Text** text field | No badge | A small label, for example NEW. |

**Style**

Shows when **Text** is set.

| Setting | Default | What it does |
| --- | --- | --- |
| **Font Size** size field | `12px` |  |
| **Color** color picker | `#fff` |  |
| **Background** color picker | `#000` |  |
| **Radius** size field | `0.5em` |  |
| **Inline Padding** size field | `0.5em` |  |
| **Block Padding** size field | `0.1em` |  |
| **Gap** size field | `1em` |  |

### Relocation

Style it in DWC Nav > Breakout Items. For a button: DWC Nav > CTA Buttons.

Style it in DWC Nav > Mobile Menu Footer and Mobile Menu Items. For a button: DWC Nav > CTA Buttons.

It takes the text color of the container. Change it in the Item group of this element.

| Setting | Default | What it does |
| --- | --- | --- |
| **Mode** dropdown | None | Moves this item out of the menu on mobile, for example a button that stays next to the menu button. Options: None, Move to header on mobile, Move to a container on mobile, Move to mobile menu footer. |
| **Return To Menu Below** dropdown | It stays in the header | Options: the breakpoints of your site, or **Custom** for your own width. Shows when **Mode** is **Move to header on mobile**. |
| **Custom Width (px)** number field | Empty | Your own width, for example 1100. Shows when **Mode** is **Move to header on mobile** and **Return To Menu Below** is **Custom**. |
| **Target Container** text field | Empty | For example `#my-div` or `.my-class`. Shows when **Mode** is **Move to a container on mobile**. |
| **At Breakpoint** dropdown | The DWC Nav breakpoint | Options: the breakpoints of your site, or **Custom** for your own width. Shows when **Mode** is **Move to a container on mobile**. |
| **Custom Width (px)** number field | Empty | Your own width, for example 1100. Shows when **Mode** is **Move to a container on mobile** and **At Breakpoint** is **Custom**. |
<!-- settings:end -->
