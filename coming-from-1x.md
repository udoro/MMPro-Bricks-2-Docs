---
icon: right-left
---

# Coming from 1.x

Version 1.x is a header template with code blocks. Version 2.0 is a plugin with its own elements. This page helps you decide, and shows where each old option is now.

***

## Do you have to move?

No. **Your 1.x header keeps working,** also with the plugin installed. It gets important fixes. New features come in 2.0.

You can use both on one site, for example your 1.x header on the live site while you build the new one.

**Stay on 1.x for now if you use:**

* **the sidebar navigation.** It isn't part of 2.0.
* **Adaptive Header Styling.** It isn't in 2.0 yet.

These small options aren't in 2.0 either:

* the lines between menu items (`--menu-item-separator-*`)
* the tablet style with two columns (`data-mobile-special-style`)

***

## How to move

There's no automatic conversion. You build the header again with the new elements. Do these steps in order:

1. Install the plugin and activate your key. See [Installation & Getting Started](getting-started.md). Your 1.x header doesn't change.
2. Create a **new** header template. Don't change the old one.
3. Add a **DWC Header**, or start with one of our [templates](templates.md).
4. Build your menu. You can bring the content of your mega menus with you: see [Copy a mega menu](#copy-a-mega-menu).
5. Set your options with the tables below.
6. Try it on one page: in **Template settings > Conditions**, choose **Individual** and pick that page.
7. Ready? Change the condition to **Entire website**. Then set the old header to **Draft** in **Bricks > Templates**.

Keep the old header as a draft until you're happy with the new one.

### Copy a mega menu

1. Open your old header in Bricks. In the Structure panel, right-click the **Content Inner** element of the mega menu and choose **Copy**.
2. Open your new header. Right-click the **DWC Mega Menu** and choose **Paste**.
3. Compare it with the old menu. Some small styles came from the 1.x code, for example lists without bullets. Set those on the elements themselves.

***

## What's different

* **No code blocks and no code signatures.** You don't need Bricks' code execution for the header anymore.
* **Settings instead of attributes and variables.** An empty setting uses its default.
* **Sticky** is a setting on the **DWC Header**. The one in Bricks' Template settings isn't used.
* **The mobile menu opens below the header,** so your logo and the menu button stay in view.
* **`#menu=` links** work the same way. The names come from the new menu items, so check your links once.

***

## Where is my option?

### Attributes on Header Pro

All on the **DWC Header**, unless the table says something else.

| 1.x | 2.0 |
| --- | --- |
| `data-overlay-header` | **Overlay > Overlay Header** |
| `data-overlay-header-mobile` | **Overlay > Overlay Header Mobile** |
| `data-allow-overlay-mobile-opacity` | **Overlay > See-Through on Mobile**. On by default. |
| `data-overlay-header-no-top-gap` | **Overlay > Remove Top Radius**. Leave **Inset Block Start** empty. |
| `data-offset-section-padding` | **Overlay > Offset Section Padding** |
| `data-sticky-overlay-special-style` | **Sticky > Special Sticky/Overlay Styles** |
| `data-fullscreen-mobile-menu` | Not needed. The mobile menu works with any number of rows. To cover the whole screen: DWC Nav, **Mobile Menu > Fullscreen Mobile Menu**. |
| `data-hide-mobile-logo` | DWC Nav, **Mobile Menu > Hide Mobile Logo In Fullscreen** |
| `data-overlay-header-optimize-adaptive-height`, `data-fix-centered-logo-fouc` | Not needed. |
| `data-no-overlay` on a page | Still works. New: **Overlay Header** in the page's own settings. See [Change it on one page](sticky-and-overlay.md#change-it-on-one-page). |
| `data-no-overlay-offset-padding` on a page | Still works. New: **Offset Section Padding** in the page's own settings. |

### Attributes on Nav (Nestable)

All on the **DWC Nav**, unless the table says something else.

| 1.x | 2.0 |
| --- | --- |
| `data-last-item-is-button` | **CTA Button** |
| `data-last-item-is-button-alignment` | **Non-Button Items Alignment** |
| `data-hide-overlay` | **Backdrop > Hide Nav Backdrop** |
| `data-caret` | **Dropdowns > Caret** |
| `data-align-dropdown-top` | On by default. To open nested dropdowns next to their item: **Nested Dropdowns > Parent-Relative Nested Dropdown**. |
| `data-global-content-width` | **Mega Menus > Mega Menu Width** |
| `data-global-content-vertical` | **Dropdowns > Dropdown Vertical Alignment** |
| `preview-buffer` | **Dropdowns > Preview Buffer Zone** |
| `data-slide-in-direction` | **Mobile Menu > Slide In Direction** |
| `data-submenu-reveal` | **Mobile Menu > Submenu Reveal**. `expand` is now **Accordion**. |
| `data-back-text` | The back button now shows the name of the open submenu. For the text of 1.x, set **Back Button > Back Text** to **Back to parent**. Change "Main Menu" in **Back To Home Menu Text**. |
| `data-hide-close-bar` | **Back Button > Hide Back Text**. The arrow stays. |
| `data-tooltip-back-text` | **Back Button > Swipe Tooltip Text** |
| `data-show-mobile-logo` | The header's logo stays in view. In a fullscreen menu: **Mobile Menu > Mobile Logo**. |
| `data-offcanvas` | **Offcanvas > Offcanvas Mode** |
| `data-below-header`, `data-match-overlay-header-width`, `data-mobile-top-transparent`, `data-show-toggle-always`, `data-overlay-on-header`, `data-align-content-bottom`, `data-optimize-stripe`, `data-single-back-button` | Not needed. |
| `data-overlay-sidebar`, `data-sidebar-back-text-on-logo` | Not in 2.0 |

### Attributes on dropdowns, mega menus and links

| 1.x | 2.0 |
| --- | --- |
| Dropdown with **Mega menu** on | The **DWC Mega Menu** element |
| **Toggle on** | **General > Open On** on the DWC Dropdown or DWC Mega Menu |
| `data-content-width` | **Panel Width** on the DWC Mega Menu |
| `data-content-align` | **Content Alignment** on the DWC Mega Menu |
| `data-submenu-reveal` | **Submenu Reveal (mobile)** on the DWC Dropdown or DWC Mega Menu |
| `data-is-button`, `data-is-icon` | **Appearance** on the DWC Dropdown or DWC Mega Menu |
| `data-menu-id` | **General > Menu ID** on the DWC Dropdown or DWC Mega Menu |
| `data-breakout-link` | DWC Menu Item, **Relocation > Mode**: **Move to header on mobile**. The number is now **Return To Menu Below**. |
| `data-breakin` | On the Bricks element, **Mega Menu Pro: Mobile > Move on mobile**: **Move to mobile menu footer** |
| `data-breakinto` | On the Bricks element, **Mega Menu Pro: Mobile > Move on mobile**: **Move to a container on mobile** |

### Options in the JS tab

All on the **DWC Nav**.

| 1.x | 2.0 |
| --- | --- |
| `minWidth`, and the breakpoint in the other code blocks | **Mobile Menu From** |
| `stripeStyle`, `adaptiveHeight` | **Dropdown Animation > Animation** |
| `menuAutoExpansion` | **Advanced > Menu Auto Expansion** |
| `swipeToClose` | **Mobile Menu > Swipe To Close** |
| `toolTip` | **Advanced > Tooltips** |
| `closeNavOnClick` | **Close Behaviour > Close Nav On Link Click** |
| `closeOnHashClickOnly` | **Close Behaviour > Only Hash Links Close** |
| `closeOnMobileOnly` | **Close Behaviour > Close On Mobile Only** |
| `closeNavOnClickExclude` | **Close Behaviour > Never Close For** |
| `breakinToNavList` | **Advanced > Breakin Into Nav List** |
| `reinitializeOnURLchange` | **Advanced > Re-init On URL Change** |
| `overlayInsideHeader` | **Backdrop > Backdrop Inside Header** |
| `CenteredLogoCONFIG` | The **Centered Logo** group |
| `shiftFactor`, `minOverflow`, `headerSelector`, `nestMenuSelector` | Not needed. |

### Variables in the CSS tab

| 1.x | 2.0 |
| --- | --- |
| `--primary-clr` | DWC Nav, **Primary Color** |
| `--header-…` | DWC Header, **Header** group |
| `--overlay-header-…` | DWC Header, **Overlay** group |
| `--menu-item-…` | DWC Nav, **Menu Items** group |
| `--chevron-…` | DWC Nav, **Dropdowns** group, under **Arrows** |
| `--dropdown-content-…` | DWC Nav, **Dropdowns** group |
| `--dropdown-item-…` | DWC Nav, **Nested Dropdown Items** group |
| `--menu-cta-…` | DWC Nav, **CTA Buttons** group |
| `--nav-overlay-backdrop-…` | DWC Nav, **Backdrop** group |
| `--mobile-menu-…` | DWC Nav, **Mobile Menu** group |
| `--back-text-…` | DWC Nav, **Back Button** group |
| `--menu-toggle-…`, `--open-icon-…` | The **DWC Mobile Toggle** |
| The rule `html.dwc-mobile` | DWC Nav, **Mobile Menu Items** group |
| The rule `.brx-sticky.scrolling` | DWC Header, **Sticky** group |

### Tabbed Navigation

It's now part of the plugin. All on the **DWC Tabbed Nav**.

| 1.x | 2.0 |
| --- | --- |
| `data-tabbed-hero` | **Tabbed Hero**. The hero content goes in a **DWC Tab Hero**. |
| `data-match-dropdown-width` | **Match Dropdown Width** |
| `data-nav-list-align` | **Layout > Tab List Align** |
| `data-nav-list-fit-content` | **Layout > Fit Content** |
| `data-content-reveal` | **Layout > Content Reveal** |
| `data-divider` | **Divider > Divider** |
| `data-bleed` | **Bleed > Bleed** |
| `data-slide-in` | On a page: **Mobile > Mobile Layout**. In a mega menu, the tabs open like your submenus. |
| `data-back-text` | **Mobile > Back Text** |
| `OPEN_FIRST_TAB` | **Behaviour > Open First Tab** |
| `CLOSE_TAB_ON_MOUSEOUT` | **Behaviour > Close On Mouse Out** |
| `TOGGLE_ON_CLICK` | **Behaviour > Open Tabs On** |
| `DESKTOP_BREAKPOINT` | Not needed. The tabs follow your menu. |
