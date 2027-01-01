---
icon: mobile-screen
---

# Mobile Menu

On small screens, your menu becomes a mobile menu. It opens when a visitor taps the **DWC Mobile Toggle**, the menu button.

![The mobile menu on a phone, closed, open, and with a submenu](images/mobile-menu.jpg)

Unless this page says something else, select the **DWC Nav** to find the settings.

***

## When it starts

**Mobile Menu From** decides when the menu becomes the mobile menu. The default is `1200px`: at that width and below, visitors get the mobile menu.

Choose one of your Bricks breakpoints, or choose **Custom** and enter a width in **Custom Width (px)**, for example `1100`.

***

## How it opens

Open the **Mobile Menu** group.

| Setting | What it does |
| --- | --- |
| **Slide In Direction** | Where the menu comes from. **Expand Down (from Header)** unrolls it under the header. |
| **Fullscreen Mobile Menu** | The menu covers the whole screen, over the header. Only the logo and the close button stay. To hide the logo too, turn on **Hide Mobile Logo In Fullscreen**. |
| **Fade In Items** | The items appear one after another. |
| **Fade Header Items While Open** | The logo and the other items in the header fade out while the menu is open. The menu button stays. Not with **Fullscreen Mobile Menu**, which covers them anyway. |
| **Width**, **Background** and **Speed** | How the menu looks and how fast it opens. |

Style the items in the **Mobile Menu Items** group. They have their own colors and sizes, so a change to your desktop menu doesn't change them.

***

## Submenus

**Mobile Menu > Submenu Reveal** decides how dropdowns and mega menus open:

* **Slide** (the default): the submenu slides in over the menu, with a back button at the top.
* **Accordion**: the submenu opens below its item.

To use another way for one submenu only, select that **DWC Dropdown** or **DWC Mega Menu** and set its own **Submenu Reveal (mobile)**.

### The back button

Open the **Back Button** group.

* **Back Text**: **Item name** (the default) shows the submenu your visitors are in, for example "Company". **Back to parent** shows where the button goes, for example "Back to Services".
* **Back To Home Menu Text**: the name of the main menu, `Main Menu` until you change it. Visitors see it in the swipe tooltip, and in the first level of submenus with **Back to parent**.
* **Hide Back Text**: only the arrow stays.

Visitors can also swipe to go back or to close the menu. To turn that off, set **Mobile Menu > Swipe To Close** to **Off**.

***

## The menu button

Select the **DWC Mobile Toggle**.

* **Hamburger Icon** changes the icon and how it turns into a close icon.
* The **Label** group adds a word next to the icon, for example `Menu`.
* The **Pill** group puts the icon on a round or pill-shaped background.
* **Behaviour > Always Visible** shows the button on desktop too.

***

## Mega menus on a phone

The content of a mega menu shows inside the mobile menu. On phones, use one column instead of several.

### Open it from the header instead

A search or a shopping bag shouldn't hide inside the mobile menu. You can keep it in the header:

1. Select the **DWC Mega Menu** and open the **Mobile Behaviour** group.
2. Turn on **Breakout**. The item now stays in the header, next to the menu button.
3. Optional: set **Submenu Reveal (mobile)** to **Accordion**. The panel then opens downwards, without a back button. Turn on **Fill Screen** to make it reach the bottom of the screen.

Items in the header get a thin border on mobile. To remove it, select the DWC Nav, open the **Breakout Items** group and set **Border Width** to `0px`. You find their colors, font size and radius there too.

***

## Offcanvas Mode

Use the mobile menu on every screen size. The menu button opens it on desktop too.

![Offcanvas Mode on desktop, with a submenu beside the menu](images/offcanvas.jpg)

Open the **Offcanvas** group and turn on **Offcanvas Mode**. You can then also use:

| Setting | What it does |
| --- | --- |
| **Flyout Offcanvas** | On desktop, submenus open next to the menu, not over it. |
| **Flyout On Hover** | They open when the mouse is over the item. |
| **Flyout Animation** | **Slide**: they come out from behind the menu. **Fade**: they appear in place. |

***

## See it in the builder

1. Choose a tablet or phone breakpoint in the toolbar.
2. Select the **DWC Nav** and turn on **Preview Mobile Menu**.
3. Click the menu button in the canvas to close and open it.

Swiping and moved elements only work on your live site, so check those on a phone.
