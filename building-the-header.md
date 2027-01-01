---
icon: sitemap
---

# Building the Header

## How the elements fit together

```
DWC Header                     the header, at the top level of the template
├── DWC Header Row             optional: a row above the menu row
├── DWC Menu Row               the row with the menu (one per header)
│   ├── DWC Logo
│   ├── DWC Nav                the menu (one per header)
│   │   ├── DWC Menu Item      a link
│   │   ├── DWC Dropdown       a list of links that opens under its item
│   │   │   ├── DWC Menu Item
│   │   │   └── DWC Dropdown   a dropdown inside a dropdown
│   │   └── DWC Mega Menu      a wide panel
│   │       └── any Bricks elements
│   └── DWC Mobile Toggle      the menu button
└── DWC Header Row             optional: a row below the menu row
```

Each element has its place:

| Element | Goes inside |
| --- | --- |
| DWC Header | The top level of a header template. Not inside a Section or Container. |
| DWC Menu Row | The DWC Header. Exactly one. |
| DWC Header Row | The DWC Header, above or below the DWC Menu Row. As many as you like. |
| DWC Logo | The DWC Menu Row or a DWC Header Row. |
| DWC Nav | The DWC Menu Row. |
| DWC Menu Item | The DWC Nav or a DWC Dropdown. |
| DWC Dropdown | The DWC Nav or another DWC Dropdown. |
| DWC Mega Menu | The DWC Nav. |
| DWC Mobile Toggle | The DWC Menu Row. |
| DWC Tabbed Nav | A DWC Mega Menu, or anywhere on a page. See [Tabbed Navigation](tabbed-navigation.md). |

**To add an element inside another one:**

1. Select the outer element in the Structure panel, for example the **DWC Nav**.
2. Click the plus icon in the toolbar at the top.
3. Click the element you want, for example **DWC Mega Menu**.

{% hint style="warning" %}
Bricks lets you drop an element anywhere, also where it doesn't work. If something doesn't show up, check its place in the Structure panel first.
{% endhint %}

***

## Menu items

Select a **DWC Menu Item** and set its **Text** and **Link**.

You can also:

* **Add a badge.** Open the **Badge** group and type a short word in the **Text** field, such as `New`.
* **Use your own content.** Turn on **Custom Link Content**, then put elements inside the menu item, for example an icon and a phone number. They show instead of Text and Link.
* **Show it on one kind of screen only.** Set **Visibility** to **Desktop only** or **Mobile menu only**.

### Turn the last items into buttons

Select the **DWC Nav** and set **CTA Button** to **Last Item**, **Last 2 Items** or **Last 3 Items**. Style them in the **CTA Buttons** group.

This only works on **DWC Menu Items**. To make a dropdown or mega menu look like a button or a round icon, use its own **Appearance** setting.

***

## The logo

Select the **DWC Logo** and choose an **Image** or an **SVG**. Set its size with **Height**. The logo links to your home page.

With an SVG, the logo can change its color when the page scrolls. See [Different colors before and after scrolling](sticky-and-overlay.md#different-colors-before-and-after-scrolling).

### Logo in the middle of the menu

1. Keep the **DWC Logo** in the **DWC Menu Row**, next to the DWC Nav. Don't move it into the menu.
2. Select the **DWC Nav**, open the **Centered Logo** group and turn on **Enable**.

On desktop, the logo then sits between your menu items. With an odd number of items, **Logo Position With Odd Count** puts it before or after the middle one.

To change the space between the logo and the items next to it, set **Logo Gap**. The other items keep their own gap.

While you're logged in, you see a line at the center of the page, so you can check the position. Visitors never see it. To hide it, set **Center Guide** to **Off**.

***

## More rows

Use a **DWC Header Row** for a phone number, language links or a second list of links.

1. Select the **DWC Header** in the Structure panel and add a **DWC Header Row**. It goes below the DWC Menu Row.
2. For a row above the menu, drag it above the DWC Menu Row in the Structure panel.
3. Select the row and add any Bricks elements to it.

Good to know:

* Each row has its own **Background** and **Sticky Background**.
* **Container Width** sets how wide the content of a row can get. Use the same width in every row, so they line up.
* You can hide rows while the page scrolls. See [Hide rows while scrolling](sticky-and-overlay.md#hide-rows-while-scrolling).

***

## Move elements on mobile

There's less space on a phone. You can move elements to another place as soon as the mobile menu is in use.

### A menu item

Select the **DWC Menu Item**, open the **Relocation** group and choose a **Mode**:

| Mode | What happens on mobile | Where to style it |
| --- | --- | --- |
| **Move to header on mobile** | The item leaves the menu and stays in the header, next to the menu button. Good for a "Book now" button. | DWC Nav, **Breakout Items** group |
| **Move to a container on mobile** | The item moves into the element you enter in **Target Container**. Enter its ID or class, for example `#my-div` or `.my-class`. | The **Item** group of the DWC Menu Item |
| **Move to mobile menu footer** | The item moves to the bottom of the mobile menu. | DWC Nav, **Mobile Menu Footer** group. The text looks like **Mobile Menu Items** |

Buttons keep the look you set in the **CTA Buttons** group of the DWC Nav.

Two buttons in the mobile menu footer stand side by side. Everything else is stacked. To change this, select the DWC Nav, open the **Mobile Menu Footer** group and set **Layout** to **Stacked** or **Side by Side**. Items that don't have enough room go below each other.

If the logo, the button and the menu button don't all fit on a small phone, set **Return To Menu Below** to a small breakpoint. Below it, the item goes back into the menu.

### Any other element in your header

In a header template, every Bricks element has a **Mega Menu Pro: Mobile** group in its Content tab. Set **Move on mobile** to **Move to mobile menu footer** or **Move to a container on mobile**. For example, you can move the phone number from your top row to the bottom of the mobile menu.

You see these moves on your live site. In the builder, every element stays in its place.

***

## Different values per breakpoint

You can set every color, size and shadow for each breakpoint. Choose the breakpoint in the toolbar, then change the setting, like with any Bricks element. The DWC settings work in Bricks' global classes too.

***

## Working in the builder

| You want to | Do this |
| --- | --- |
| Edit a dropdown or mega menu | Select it, or anything inside it. It opens and stays open while it's selected. |
| Keep a panel open while you style the DWC Nav | Turn on **Keep Open** on the DWC Dropdown or DWC Mega Menu. |
| See the mobile menu | Choose a tablet or phone breakpoint in the toolbar. Then select the **DWC Nav** and turn on **Preview Mobile Menu**. |
| See a header with white text | Select the **DWC Header**, open the **Builder** group and turn on **Dark Mode**. The canvas gets a dark background. |
| Try a sticky, overlay or glass header | Select the **DWC Header**, open the **Builder** group and turn on **Demo Content**. You get a page behind the header that you can scroll. |

These settings only change the builder. They do nothing on your live site.

**Stripe Style** and **Adaptive Height** only run on your live site.
