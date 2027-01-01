# DWC Nav

The menu. It goes inside the **DWC Menu Row** and holds **DWC Menu Items**, **DWC Dropdowns** and **DWC Mega Menus**. Use one per header.

Its settings style every item and every panel in it. A setting on a single DWC Dropdown or DWC Mega Menu wins over the one here.

## Settings

<!-- settings:start -->
### At the top of the panel

| Setting | Default | What it does |
| --- | --- | --- |
| **Use WordPress Menu** toggle | Off | Adds the items of a WordPress menu. |
| **Menu** dropdown | Empty | A menu from **Appearance > Menus**. Sub-menus become dropdowns. Shows when **Use WordPress Menu** is on. |
| **Position** dropdown | Before | Before or after the elements added here. Options: Before, After. Shows when **Use WordPress Menu** is on. |
| **Primary Color** color picker | `var(--primary, crimson)` | Hover color, underline, and buttons on hover. |
| **Mobile Menu From** dropdown | `1200px` | At this width and below, the menu is the mobile menu. Options: the breakpoints of your site, or **Custom** for your own width. |
| **Custom Width (px)** number field | Empty | Your own width, for example 1100. Shows when **Mobile Menu From** is **Custom**. |
| **CTA Button** dropdown | None | Turns the last menu items into buttons. Style them in the **CTA Buttons** group. Options: None, Last Item, Last 2 Items, Last 3 Items. |
| **Non-Button Items Alignment** dropdown | With the buttons | Options: With the buttons, Left, Center. Shows when **CTA Button** is not **None**. |
| **Preview Mobile Menu** toggle | Off | Shows the mobile menu open at mobile sizes. Builder only, no effect on the live site. |

### Menu Items

Font family, letter spacing and line height: Style tab > Typography.

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | Primary Color |  |
| **Active Color** color picker | Hover Color | The current page's item. |
| **Background** color picker | None |  |
| **Hover Background** color picker | Primary Color at 5% |  |
| **Active Background** color picker | None |  |
| **Font Size** size field | `15px` |  |
| **Font Weight** text field | `500` |  |
| **Inline Padding** size field | `clamp(12px, 9.8px + 0.56vw, 17.6px)` |  |
| **Block Padding** size field | `16px` |  |
| **Border Width** size field | `0px` |  |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | `#ddd` |  |
| **Radius** size field | `50vw` |  |
| **Gap Between Items** size field | 6px. 0px with Stripe Style or Adaptive Height | Space between the menu items. |
| **Active Underline Color** color picker | Primary Color |  |
| **Underline Open Items** toggle | Off | Also under an item you hover or open, not only under the current page. Shows when **Active Underline Height** is set. |
| **Active Underline Height** size field | `0px` | Above 0 underlines the current page's item. |
| **Hover Effect** dropdown | None | Options: None, Text Roll. |
| **Text Roll Padding** size field | `16px` | Shows when **Hover Effect** is **Text Roll**. |

### CTA Buttons

Shows when **CTA Button** is not **None**.

**CTA Button (last)**

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | Primary Color |  |
| **Inline Padding** size field | 1.3 x the menu item padding |  |
| **Block Padding** size field | The menu item padding |  |
| **Border Width** size field | `0px` |  |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | `#000` |  |
| **Radius** size field | `50vw` |  |

**CTA Button 2**

Shows when **CTA Button** is **Last 2 Items** or **Last 3 Items**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | Primary Color |  |
| **Inline Padding** size field | 1.3 x the menu item padding |  |
| **Block Padding** size field | The menu item padding |  |
| **Border Width** size field | As the last button |  |
| **Border Style** dropdown | As the last button | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | As the last button |  |
| **Radius** size field | As the last button |  |

**CTA Button 3**

Shows when **CTA Button** is **Last 3 Items**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | Primary Color |  |
| **Inline Padding** size field | 1.3 x the menu item padding |  |
| **Block Padding** size field | The menu item padding |  |
| **Border Width** size field | As the last button |  |
| **Border Style** dropdown | As the last button | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | As the last button |  |
| **Radius** size field | As the last button |  |

**Mobile**

| Setting | Default | What it does |
| --- | --- | --- |
| **Max Width** size field | `100%` |  |
| **Gap Offset** size field | `0px` | Space between 2 or 3 buttons. |
| **Breakout Gap** size field | `20px` | Between a button moved into the header and the toggle. |

### Dropdowns

For every panel: nested dropdowns and mega menus.

| Setting | Default | What it does |
| --- | --- | --- |
| **Offset Gap** size field | 0px. 16px with Stripe Style | Space between the header and the dropdowns. |
| **Caret** toggle | Off | A pointer above the open panel, as big as the Offset Gap allows. Set an Offset Gap to see it. Stripe Style has its own. |
| **Background** color picker | `var(--white, #fff)` |  |
| **Shadow** shadow field | `0 5px 50px -10px rgb(0 0 0 / 20%)` |  |
| **Radius** size field | `0px` |  |
| **Border Size** size field | `1px` |  |
| **Border Color** color picker | `transparent` |  |
| **Hover Buffer Height** size field | Automatic | An invisible area that keeps a dropdown open on the way to it. |
| **Preview Buffer Zone** toggle | Off | Colors the areas that keep a dropdown open. You see them in the builder and, while you are logged in, on your site. Visitors never see them. |

**Arrows**

| Setting | Default | What it does |
| --- | --- | --- |
| **Arrow Visibility** dropdown | Show | Options: Show, Hide, Hide on mobile, Hide on desktop. |
| **Size** size field | `1.2em` |  |
| **Color** color picker | Menu Items > Color |  |
| **Hover Color** color picker | Menu Items > Hover Color |  |
| **Gap** size field | `10px` |  |

**Behaviour**

| Setting | Default | What it does |
| --- | --- | --- |
| **Dropdown Vertical Alignment** dropdown | Menu Row | The row or element that dropdowns open below. Options: Menu Row, Last Visible Row, Custom Element. |
| **Selector** text field | Empty | For example `#my-row` or `.my-class`. Shows when **Dropdown Vertical Alignment** is **Custom Element**. |

### Nested Dropdowns

| Setting | Default | What it does |
| --- | --- | --- |
| **Parent-Relative Nested Dropdown** toggle | Off | Nested dropdowns open next to their item, not lined up with the menu. Shows when **Dropdown Animation > Animation** is **None**. |
| **Nested Dropdown Width** size field | `200px` |  |
| **Nested Offset Gap** size field | `0px` | Space between a dropdown and the one beside it. |
| **Inline Padding** size field | A third of the item radius, at most 0.5em |  |
| **Block Padding** size field | Inline Padding |  |
| **Blend Open Dropdowns** dropdown | On | Square corners where open dropdowns touch. |
| **Active Overlay** dropdown | On | Dims the parent while a nested dropdown is open. |
| **Active Overlay Color** color picker | `rgb(30 50 100 / 10%)` | Shows when **Active Overlay** is not **Off**. |
| **Inactive Blur** size field | No blur | Blurs the other items of the parent, not the open one. Shows when **Active Overlay** is not **Off**. |
| **Nested Buffer Width** size field | `50px` | An invisible area beside nested dropdowns that keeps them open. |

### Nested Dropdown Items

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | Menu Items > Hover Color |  |
| **Background** color picker | None |  |
| **Hover Background** color picker | Primary Color at 5% |  |
| **Font Size** size field | Menu Items > Font Size |  |
| **Inline Padding** size field | Menu Items > Inline Padding |  |
| **Block Padding** size field | Menu Items > Block Padding |  |
| **Radius** size field | Dropdowns > Radius |  |

### Mega Menus

| Setting | Default | What it does |
| --- | --- | --- |
| **Mega Menu Width** text field | `1200px` | A size, or a selector to match its width. Full width: `.dwc-header`. |
| **Inner Width** size field | `100%` | Maximum width of the content inside. |
| **Inner Alignment** dropdown | Center | Where the content stands in the panel when Inner Width makes it narrower. Options: Left, Center, Right. Shows when **Inner Width** is set. |

### Dropdown Animation

| Setting | Default | What it does |
| --- | --- | --- |
| **Animation** dropdown | None | What happens when the mouse moves from one mega menu to the next. Stripe Style: one panel glides and resizes. Adaptive Height: the header grows or shrinks to the next menu. You see it on the live site, not in the builder. Options: None, Stripe Style, Adaptive Height. |
| **Animate Adaptive Content** toggle | Off | The content slides in from the side. Shows when **Animation** is **Adaptive Height**. |
| **No Caret** toggle | Off | Stripe Style shows a pointer above the open panel. With an Offset Gap of 0 it goes by itself. Shows when **Animation** is **Stripe Style**. |

**Style**

Shows when **Animation** is not **None**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | Dropdowns > Background |  |
| **Border Width** size field | Dropdowns > Border Size |  |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | Dropdowns > Border Color |  |
| **Shadow** shadow field | `0 0 30px rgb(39 50 59 / 10%)` |  |
| **Stripe Radius** size field | `16px` | Shows when **Animation** is **Stripe Style**. |

### Backdrop

| Setting | Default | What it does |
| --- | --- | --- |
| **Hide Nav Backdrop** toggle | Off | No shade behind open menus. |
| **Backdrop Inside Header** toggle | Off | Shows when **Hide Nav Backdrop** is off. |
| **Blur** size field | `0px` | Shows when **Hide Nav Backdrop** is off. |
| **Color** color picker | `rgb(0 0 0 / 30%)` | Shows when **Hide Nav Backdrop** is off. |

### Centered Logo

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | On desktop, the logo sits in the middle of the items. |
| **Logo Gap** size field | 12px more than Gap Between Items | Space on each side of the logo. Shows when **Enable** is on. |
| **Center Guide** dropdown | On | A center line that only logged-in admins see. Shows when **Enable** is on. |
| **Force Perfect Centering** dropdown | On | Adds space so the logo is exactly in the center. Shows when **Enable** is on. |
| **Nudge (px)** number field | `0` | Negative: left. Positive: right. From -200 to 200. Shows when **Enable** is on. |
| **Allow Odd Item Count** dropdown | On | Shows when **Enable** is on. |
| **Logo Position With Odd Count** dropdown | After | Before or after the middle item. Options: Before, After. Shows when **Enable** is on and **Allow Odd Item Count** is not **Off**. |

### Close Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Close Nav On Link Click** dropdown | On |  |
| **Only Hash Links Close** toggle | Off | Only links like `#about` close the menu. Shows when **Close Nav On Link Click** is not **Off**. |
| **Close On Mobile Only** toggle | Off | Desktop dropdowns stay open. Shows when **Close Nav On Link Click** is not **Off**. |
| **Never Close For** text field | `.js-wpml-ls-item-toggle` | A CSS selector, for example `.my-class`. Shows when **Close Nav On Link Click** is not **Off**. |

### Mobile Menu

The mobile menu can also show on desktop (Offcanvas Mode), so it has its own settings.

| Setting | Default | What it does |
| --- | --- | --- |
| **Slide In Direction** dropdown | Right | Options: Right, Left, Top, Bottom, Right Top, Right Bottom, Expand Down (from Header). |
| **Submenu Reveal** dropdown | Slide | Slide: a new panel slides in. Accordion: opens below its item. Options: Slide, Accordion. |
| **Fade Items On Slide** toggle | Off | The items fade out as a submenu slides in. Shows when **Submenu Reveal** is not **Accordion**. |
| **Fade Header Items While Open** toggle | Off | The logo and items in the header fade out. The toggle stays. Shows when **Fullscreen Mobile Menu** is off. |
| **Fade In Items** toggle | Off | The items fade in one after another. |
| **Fullscreen Mobile Menu** toggle | Off | Covers the whole screen, above the header. |
| **Transparent Mobile Top** dropdown | On | No background behind the close button. Shows when **Fullscreen Mobile Menu** is off. |
| **Mobile Logo** image field | The header's logo | Shows when **Fullscreen Mobile Menu** is on and **Hide Mobile Logo In Fullscreen** is off. |
| **Hide Mobile Logo In Fullscreen** toggle | Off | Only the close button stays at the top. Shows when **Fullscreen Mobile Menu** is on. |
| **Swipe To Close** dropdown | On | Swipe to close the menu or go back from a submenu. |
| **Reset Nav At Breakpoint** dropdown | On | Closes open menus when the screen crosses the mobile breakpoint. |

**Style**

| Setting | Default | What it does |
| --- | --- | --- |
| **Width** size field | `450px` | Never wider than the screen. |
| **Background** color picker | DWC Header's Background |  |
| **Radius** size field | DWC Header's Overlay Radius |  |
| **Top Bar Background** color picker | DWC Header's Background |  |
| **Speed** number field | `1.2` | Opening and closing speed. From 0.1 to 5. |
| **Easing** text field | `cubic-bezier(0.3, 0.68, 0.1, 1)` |  |
| **Submenu Slide-out Distance** size field | `100%` | How far to the side a closed submenu waits. |
| **Submenu Slide-out Opacity** number field | `1` | Its opacity there. Below 100% distance, use 0. From 0 to 1. |
| **Mobile Logo Size** size field | `60px` | Height of the Mobile Logo image. |

### Mobile Menu Items

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | Primary Color |  |
| **Background** color picker | None |  |
| **Font Size** size field | `18px` |  |
| **Font Weight** text field | The desktop weight |  |
| **Border Width** size field | `1px` |  |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | `rgb(0 0 0 / 10%)` |  |
| **Inline Padding** size field | `clamp(12px, 9.8px + 0.56vw, 17.6px)` |  |
| **Block Padding** size field | `16px` |  |
| **Expanded Parent Color** color picker | `var(--white, #fff)` | An open parent, in Accordion. |
| **Expanded Parent Background** color picker | `var(--black, #000)` |  |
| **Indent** size field | `9.6px` | Of nested items, in Accordion. |
| **Indent Line Width** size field | `1px` |  |
| **Indent Line Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. |
| **Indent Line Color** color picker | `rgb(40 60 150 / 20%)` |  |
| **Indent Background** color picker | `rgb(40 60 150 / 5%)` |  |

### Breakout Items

Items moved into the header on mobile: DWC Menu Item > Relocation, DWC Mega Menu > Breakout. Buttons keep the look of CTA Buttons.

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | Mobile Menu Items > Color |  |
| **Hover Color** color picker | Mobile Menu Items > Hover Color |  |
| **Background** color picker | Mobile Menu Items > Background |  |
| **Hover Background** color picker | Background |  |
| **Font Size** size field | Mobile Menu Items > Font Size |  |
| **Font Weight** text field | `Mobile Menu Items > Font Weight` |  |
| **Border Width** size field | `1px` |  |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double. |
| **Border Color** color picker | Primary Color at 50% |  |
| **Inline Padding** size field | `0.5em` |  |
| **Block Padding** size field | `0.25em` |  |
| **Radius** size field | Menu Items > Radius |  |

### Mobile Menu Footer

Shows when **Advanced > Breakin Into Nav List** is off.

Items moved to the bottom of the mobile menu: DWC Menu Item > Relocation. They look like Mobile Menu Items, buttons like CTA Buttons. Live site only.

| Setting | Default | What it does |
| --- | --- | --- |
| **Layout** dropdown | Automatic | Automatic: two buttons stand side by side, everything else is stacked. Items without enough room go below each other. Options: Automatic, Stacked, Side by Side. |
| **Gap** size field | `16px` |  |
| **Background** color picker | Mobile Menu > Background |  |
| **Inline Padding** size field | Mobile Menu Items > Inline Padding |  |
| **Block Padding** size field | Mobile Menu Items > Block Padding |  |

### Back Button

| Setting | Default | What it does |
| --- | --- | --- |
| **Hide Back Text** toggle | Off | Shows only the arrow. |
| **Back Text** dropdown | Item name | Item name: the submenu you are in. Back to parent: where the button goes. Options: Item name, Back to parent. Shows when **Hide Back Text** is off. |
| **Back To Home Menu Text** text field | `Main Menu` | The name of the main menu in the swipe tooltip, and in Back to parent. |
| **Swipe Tooltip Text** text field | `Swipe > back to` | The parent name is added after it. Shows when **Advanced > Tooltips** is not **Off**. |

**Style**

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Font Size** size field | `16px` |  |
| **Font Weight** text field | `500` |  |
| **Text Transform** dropdown | Uppercase | Options: Uppercase, None, Capitalize, Lowercase. |
| **Background** color picker | Mobile Menu > Background |  |
| **Icon Size** size field | `20px` |  |

### Offcanvas

| Setting | Default | What it does |
| --- | --- | --- |
| **Offcanvas Mode** toggle | Off | Uses the mobile menu on every screen size. |
| **Flyout Offcanvas** toggle | Off | Submenus open beside the side panel. Shows when **Offcanvas Mode** is on. |
| **Flyout On Hover** toggle | Off | On desktop, flyouts open on hover. Shows when **Offcanvas Mode** is on and **Flyout Offcanvas** is on. |
| **Flyout Animation** dropdown | Slide | Slide: flyouts come out from behind the menu. Fade: they appear in place. Options: Slide, Fade. Shows when **Offcanvas Mode** is on and **Flyout Offcanvas** is on. |

### Advanced

| Setting | Default | What it does |
| --- | --- | --- |
| **Aria Label** text field | `Menu` | What screen readers say for the menu. |
| **Menu Auto Expansion** dropdown | On | The mobile menu opens at the submenu of the current page. |
| **Tooltips** dropdown | On | The swipe tip in mobile submenus. |
| **Re-init On URL Change** toggle | Off | For sites that change pages without a full reload. |
| **Breakin Into Nav List** toggle | Off | Elements you move into the mobile menu go into the list of items, not below it. |
| **Dropdown Edge Gutter (px)** number field | `25` | Smallest space between a dropdown and the screen edge. From 0 to 200. |
<!-- settings:end -->
