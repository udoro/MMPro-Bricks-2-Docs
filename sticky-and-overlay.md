---
icon: arrows-up-to-line
---

# Sticky & Overlay Header

All settings on this page are on the **DWC Header**. Use these, and not the sticky header settings in Bricks' **Template settings**. Those do nothing with a DWC Header.

To try them in the builder, open the **Builder** group and turn on **Demo Content**.

***

## Sticky header

Open the **Sticky** group and turn on **Sticky Header**. The header now stays at the top while the page scrolls.

**Sticky Background** sets the background once the page has scrolled. The rows have the same setting, for a different color per row.

### Hide rows while scrolling

You can hide some rows while the visitor scrolls down, and bring them back when they scroll up. Rows are counted from the top: the first row is Row 1.

| Setting | What it does |
| --- | --- |
| **Scroll Down Visibility** | What hides while scrolling down: one row, all rows but one, or the whole header. |
| **Scroll Up Visibility** | What comes back while scrolling up. **Stay Hidden**: the rows only come back at the top of the page. |
| **Scroll Visibility Distance** | How far the page scrolls before rows hide. The default is `200px`. |

**Example:** you have a top bar with a phone number (Row 1) and the menu (Row 2). Set **Scroll Down Visibility** to **Hide Row 1** and **Scroll Up Visibility** to **Show All Rows**. The phone number goes away while visitors read, and comes back as soon as they scroll up.

![A header with two rows at the top of the page, and with one row after scrolling](images/sticky-rows.jpg)

***

## Overlay header

An overlay header floats over the first section of your page, for example over a large photo.

1. Open the **Overlay** group and turn on **Overlay Header**. For phones, turn on **Overlay Header Mobile** too.
2. Set **Overlay > Background** to transparent, or to a color you can see through.
3. Does the header cover your content? Turn on **Offset Section Padding**. It adds space at the top of the first section on every page. Set how much in **Section Offset Padding**.

### A floating bar

For a header that floats as a rounded bar, set these in the **Overlay** group:

* **Width**, for example `1200px`
* **Inset Block Start**, for example `16px`: the space above the header
* **Inset Inline**, for example `16px`: the space on both sides on small screens
* **Radius**, for example `16px`

With more than one row, turn on **All Rows** to give every row this look. **Merge Rows** joins them into one bar.

***

## Different colors before and after scrolling

An overlay header on a dark photo needs white text. Once the page has scrolled and the header is white, the text has to be dark.

1. Turn on **Sticky > Sticky Header**.
2. Turn on **Sticky > Special Sticky/Overlay Styles**. Five new groups appear.
3. Set the colors for each state. Leave a color empty to keep the normal one.

| Group | When it's used |
| --- | --- |
| **State: Before Scrolling** | At the top of the page. |
| **State: Before Scrolling, Menu Open** | At the top of the page, while a dropdown is open. |
| **State: After Scrolling** | When the page has scrolled. |
| **State: After Scrolling, Menu Open** | When the page has scrolled and a dropdown is open. |
| **State: Mobile Menu Open** | While the mobile menu is open. |

**Example:** for a header that starts see-through with white text, set **Overlay > Background** to transparent and **Sticky > Sticky Background** to white. Then set **Menu Item Color**, **Logo Color** and **Toggle Color** to white in **State: Before Scrolling**.

**Logo Color** works for an SVG logo or a text logo. A photo or PNG keeps its colors.

***

## Liquid Glass

Open the **Liquid Glass** group and turn on **Enable**. The header looks like a piece of glass that bends the page behind it. Give the header a see-through **Background**, or you won't see it.

Change **Distortion**, **Surface Depth**, **Shininess** and **Saturate** until you like it. The bending shows in Chrome and Edge. Other browsers show a blur.

***

## Change it on one page

A page can have its own sticky and overlay header. For example: an overlay header only on the home page.

1. Open the page with Bricks. Not the header, the page itself.
2. Click the gear icon in the toolbar at the top, then **Page settings**.
3. Open the **Mega Menu Pro** group and choose what this page needs. The header in the canvas changes at once.
4. Save.

| Setting | Choices |
| --- | --- |
| **Sticky Header** | **On** or **Off** |
| **Overlay Header** | **On**, **Desktop only** or **Off** |
| **Special Sticky/Overlay Styles** | **On** or **Off**. With **Off**, the header keeps its normal colors. |
| **Offset Section Padding** | **On** or **Off** |

Leave a setting empty to follow the **DWC Header**. Colors, widths and the size of the padding always come from the **DWC Header**.

**Example: overlay only on the home page.** Leave **Overlay Header** off on the **DWC Header**. On the home page, set **Overlay Header** to **On**.

**Example: a page with a light first section.** Your header starts with white text, and on this page you can't read it. Set **Special Sticky/Overlay Styles** to **Off** on that page. The header still floats, with its normal colors.

Good to know:

* With **Overlay Header** set to **Off**, the special styles go off too. To keep them, set **Special Sticky/Overlay Styles** to **On**.
* You can do the same in a single post, archive or content template. It then counts for every page that uses the template. If a page has its own setting, the page wins.

***

## Links to a section

When a link like `#about` scrolls to a section, the header doesn't cover the section's title. To change the space above it, set **Sticky > Scroll Margin**.
