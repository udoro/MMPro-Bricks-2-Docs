# DWC Tabbed Nav

Tabs with their content beside them. It goes inside a **DWC Mega Menu**, inside a **DWC Tab** (tabs in a tab), or anywhere on a page. It holds one **DWC Tab List** and, for a Tabbed Hero, one **DWC Tab Hero**.

See [Tabbed Navigation](../tabbed-navigation.md).

## Settings

<!-- settings:start -->
### At the top of the panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Tabbed Hero** toggle | Off | On a page: a hero with tabs, add a DWC Tab Hero. In a mega menu: only the tabs show until one opens. |
| **Match Dropdown Width** toggle | Off | The menu item is as wide as the tab list. Shows when **Tabbed Hero** is on. |
| **Tab List Width** size field | `250px` |  |
| **Active Color** color picker | `var(--black, #000)` | The open tab, and a tab you hover. |

### Behaviour

Desktop. On mobile, tabs open with a tap.

| Setting | Default | What it does |
| --- | --- | --- |
| **Open Tabs On** dropdown | The mega menu's Open On | Options: Hover, Click. |
| **Open First Tab** dropdown | Yes. With Tabbed Hero: No | Options: Yes, No. |
| **Open First Tab On Mobile** dropdown | No | On a page, with Mobile Layout: Accordion. Options: Yes, No. Shows when **Mobile > Mobile Layout** is not **Slide In**. |
| **Close On Mouse Out** dropdown | No. With Tabbed Hero: Yes | Options: Yes, No. |

### Mobile

| Setting | Default | What it does |
| --- | --- | --- |
| **Mobile Layout** dropdown | Slide In. With Tabbed Hero: Accordion | On a page. In a mega menu, tabs follow its Submenu Reveal. Options: Slide In, Accordion. |
| **Hero Position** dropdown | Below Tabs | Options: Below Tabs, Above Tabs. Shows when **Tabbed Hero** is on. |
| **Back Text** dropdown | As set on the DWC Nav | Options: Tab name, Custom. |
| **Custom Back Text** text field | `Back` | Shows when **Back Text** is **Custom**. |

**Mobile Back Button**

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | The DWC Nav's. On a page: Active Color |  |
| **Background** color picker | The mobile menu's. On a page: Content > Background |  |

### Layout

| Setting | Default | What it does |
| --- | --- | --- |
| **Tab List Align** dropdown | Top | Options: Top, Center, Bottom. |
| **Fit Content** dropdown | Off | The tab list is only as tall as its tabs. Options: Off, First level, All levels. |
| **Content Reveal** dropdown | None | Options: None, Fade in, Wipe. |

### Tab List

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `rgb(0 0 0 / 4%)` |  |
| **Inline Padding** size field | `0px` |  |
| **Mobile Inline Padding** size field | `0px` |  |
| **Block Padding** size field | `28px` |  |

### Tabs

Desktop. In the mobile menu, tabs look like the menu's dropdown items.

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Font Size** size field | `14px` |  |
| **Font Weight** text field | `500` |  |
| **Inline Padding** size field | The DWC Nav's item padding |  |
| **Block Padding** size field | `12px` |  |
| **Radius** size field | `0px` |  |
| **Active Background** color picker | `var(--white, #fff)` | Also the content background, unless you set that. |

### Arrow & Icon

| Setting | Default | What it does |
| --- | --- | --- |
| **Arrow Color** color picker | `gray` |  |
| **Arrow Size** size field | `16px` |  |
| **Icon Size** size field | `24px` |  |
| **Icon Gap** size field | `12px` |  |
| **Icon Color** color picker | The tab's text color |  |

### Content

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | Tabs > Active Background |  |
| **Padding** size field | `28px` |  |
| **Mobile Padding** size field | Tabs > Inline Padding |  |
| **Height** size field | `200px` | Until the tabs have loaded. Then it fits the open tab. |
| **Width** size field | 100%. Tabbed Hero on a page: 80% of the hero. In a mega menu: 70% |  |

### Divider

| Setting | Default | What it does |
| --- | --- | --- |
| **Divider** toggle | Off | A line between the tab list and the content. |
| **Color** color picker | `rgb(0 0 0 / 20%)` | Shows when **Divider** is on. |
| **Width** size field | `1px` | Shows when **Divider** is on. |
| **Inset** size field | `0px` | Space above and below the line. Shows when **Divider** is on. |

### Bleed

| Setting | Default | What it does |
| --- | --- | --- |
| **Bleed** dropdown | On | The open tab's background runs into the content. |
| **Background** color picker | Tabs > Active Background | Shows when **Bleed** is not **Off**. |
| **Height** size field | The tab's height | Shows when **Bleed** is not **Off**. |
<!-- settings:end -->
