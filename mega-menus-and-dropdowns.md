---
icon: table-columns
---

# Mega Menus & Dropdowns

## Which one do you need?

| | DWC Dropdown | DWC Mega Menu |
| --- | --- | --- |
| What goes inside | DWC Menu Items and more DWC Dropdowns | Any Bricks elements |
| Width | Narrow | As wide as you like |
| Good for | A list of links | Columns, images, buttons, posts, tabs |

***

## Mega menus

### Build one

1. Select the **DWC Nav** in the Structure panel and add a **DWC Mega Menu**. It comes with sample content.
2. Set its **Text**, for example `Products`.
3. Delete the sample content, or change it. For your own design, add one **Block** or **Div** and build everything inside it.
4. Set the layout on that Block or Div, for example a grid with three columns.
5. Set the **Panel Width** on the DWC Mega Menu.

You can also start with one of our [starter templates](templates.md#use-a-starter-template-in-a-mega-menu).

### Set the width

| Panel Width | What you get |
| --- | --- |
| Empty | The width from the DWC Nav: **Mega Menus > Mega Menu Width**. It's `1200px` until you change it. |
| `900px` | A panel 900px wide. It never gets wider than the screen. |
| `.dwc-header` | As wide as your header. |
| `.my-class` or `#my-id` | As wide as the element with that class or ID. |

**Inner Width** limits the content inside the panel. For example, set **Panel Width** to `.dwc-header` and **Inner Width** to `1200px`. The background then goes across the whole header, and your columns stay in the middle.

### Set the position

**Content Alignment** decides where the panel opens:

* **Header Center** (the default): centered on the header.
* **Left**, **Center** or **Right**: lined up with its menu item. Use this for narrow panels.

***

## Dropdowns

1. Select the **DWC Nav** and add a **DWC Dropdown**. It comes with two DWC Menu Items.
2. Set its **Text**, for example `Company`.
3. Set the **Text** and **Link** of each **DWC Menu Item** inside it. Add more if you need them.
4. For a second level, select the DWC Dropdown and add another **DWC Dropdown**.

### Dropdowns inside dropdowns

By default, a nested dropdown starts at the top of the dropdown it belongs to. If one list is shorter than the other, the edges don't line up. Choose one of these to fix that. Don't use both together.

* **Equal Heights:** select the outer **DWC Dropdown** and turn it on in the **Behaviour** group. All dropdowns inside get the same height.
* **Parent-Relative Nested Dropdown:** select the **DWC Nav** and turn it on in the **Nested Dropdowns** group. Each nested dropdown then opens right next to its own item.

When there's no room on one side of the screen, a nested dropdown opens on the other side.

***

## Settings for both

Select the DWC Dropdown or DWC Mega Menu.

| Setting | Where | What it does |
| --- | --- | --- |
| **Link** | At the top | The text links to a page. The arrow still opens the panel. |
| **Open On** | **General** group | **Hover or click**, only **Hover**, or only **Click**. |
| **Visibility** | **General** group | Show it on desktop only, or in the mobile menu only. |
| **Menu ID** | **General** group | A fixed name for [Open in Menu](open-in-menu.md) links. |
| **Appearance** | **Appearance** group | Shows the item as a **Button** or as a round **Icon**, for example for search. |
| **No Arrow** | **Arrow** group | Hides the arrow next to the text. |

***

## Style all panels at once

Select the **DWC Nav** and use these groups:

| Group | What it styles |
| --- | --- |
| **Dropdowns** | Background, shadow, radius and border of every panel. The arrows too. |
| **Nested Dropdowns** and **Nested Dropdown Items** | The lists inside a DWC Dropdown. |
| **Mega Menus** | The width of every mega menu. |
| **Backdrop** | The shade over the page behind an open menu. Change its color and blur, or hide it. |

A setting on one DWC Dropdown or DWC Mega Menu wins over the DWC Nav.

### Space between the header and the panels

Set **Dropdowns > Offset Gap** on the DWC Nav, for example to `12px`. The panel stays open while the mouse crosses the gap.

***

## Stripe Style and Adaptive Height

These change what happens when the mouse moves from one mega menu to the next. Select the **DWC Nav**, open the **Dropdown Animation** group and choose one in **Animation**:

* **Stripe Style:** one panel glides to the next menu and changes its size on the way. Give each mega menu its own **Panel Width** to see it well. The panel stands 16px below the header, with a small caret. Change the space in **Dropdowns > Offset Gap**. With `0` the caret goes too.
* **Adaptive Height:** the header grows or shrinks to the height of the next menu.

![Stripe Style: the panel glides from one menu to the next](images/stripe-style.jpg)

Style the panel in the same group. You only see the movement on your live site.

***

## Good to know

* **Build content that can get narrow.** In [Offcanvas Mode](mobile-menu.md#offcanvas-mode), a mega menu opens in a narrow panel on a large screen too. Bricks' breakpoints look at the screen, so they don't help there. Use a grid that wraps by itself, like the one in the sample content.

***

## Accessibility

This works by itself. You don't have to set it up.

| Key | What it does |
| --- | --- |
| **Tab** | Goes to the next link or button |
| **Arrow keys** | Move through the menu and into its lists |
| **Enter** or **Space** | Opens or closes a menu |
| **Home** and **End** | Go to the first or last link of a list |
| **Escape** | Goes back one level, or closes the menu |

* **Mobile menu:** while it's open, the Tab key stays inside the menu and its button.
* **Screen readers** say if a menu is open or closed, and which link is the current page.
* **Less motion:** if a visitor has turned off animations on their device, menus open without sliding.

Is your site in another language? Then translate the names that screen readers say: **Aria Label** on the **DWC Nav**, the **DWC Logo** and the **DWC Mobile Toggle**.
