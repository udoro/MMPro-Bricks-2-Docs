---
icon: wrench
---

# Troubleshooting

## The DWC elements aren't in the elements panel

Your license key isn't active on this site. Go to **Bricks > Mega Menu Pro** and check the **Status**. See [License & Updates](license-and-updates.md).

If the key is active, go to **Bricks > Elements** and check that the DWC elements are turned on. Then reload the builder.

***

## A DWC element shows a notice instead of its settings

Your license key isn't active. Activate it in **Bricks > Mega Menu Pro**, then reload the builder.

***

## My header doesn't show on the site

Check these in order:

1. The template is published: **Bricks > Templates**.
2. Its **Template type** is **Header**.
3. It has a condition: in the builder, **Settings > Template settings > Conditions**. See [Choose where it shows](getting-started.md#step-3-choose-where-it-shows).
4. There's no other header with the same condition. Set the other one to **Draft**.

***

## I added an element, but it doesn't show

Look at the Structure panel. The element is probably in the wrong place. For example, a **DWC Mega Menu** only works directly inside the **DWC Nav**. See [How the elements fit together](building-the-header.md#how-the-elements-fit-together).

***

## A template landed outside my mega menu

Undo it with **Ctrl+Z** (**Cmd+Z** on a Mac). Select the **DWC Mega Menu** first, then insert the template again. See [Templates](templates.md#use-a-starter-template-in-a-mega-menu).

***

## "Mega Menu Pro" isn't in the list of template sources

1. Check that your license key is active in **Bricks > Mega Menu Pro**. Click **Check again** there.
2. Reload the builder.

Do you see the starter templates, but no headers and pages? They come with the version that has **Demo Layouts** in its name, and with the All Access Membership.

***

## A panel stays open in the builder

**Keep Open** is on. Turn it off on the **DWC Dropdown** or **DWC Mega Menu**. For a tab, it's **Show Content** on the **DWC Tab**. Visitors never see this.

***

## Stripe Style or Adaptive Height do nothing

You only see them on your live site, on desktop, when the mouse moves from one mega menu to the next. With one mega menu, there's nothing to see.

***

## I get the mobile menu on my laptop

The mobile menu starts at 1200px. If your browser window is narrower than that, you get the mobile menu. To start it later, select the **DWC Nav** and change **Mobile Menu From**.

***

## My header isn't sticky

* Turn on **Sticky > Sticky Header** on the **DWC Header**. The sticky setting in Bricks' Template settings does nothing here.
* Is it only on one page? Look in that page's **Page settings > Mega Menu Pro**. See [Change it on one page](sticky-and-overlay.md#change-it-on-one-page).

***

## The header covers the top of my page

That's an overlay header. Turn on **Overlay > Offset Section Padding** on the **DWC Header**. See [Overlay header](sticky-and-overlay.md#overlay-header).

***

## White text on a white panel

The colors of the menu items don't change the panels. For a dark design, set these on the **DWC Nav**:

* **Dropdowns > Background**: the panels
* **Nested Dropdown Items > Color**: the links in dropdowns
* **Mobile Menu > Background** and **Mobile Menu Items > Color**: the mobile menu

***

## A `#menu=` link doesn't open anything

* Check the name. It's the item's text in small letters, with dashes between the words. See [What's the name?](open-in-menu.md#whats-the-name)
* Did you change the item's text? Then the name changed too. Give the item a **Menu ID**.
* Try it on your live site. It doesn't work in the builder.

***

## My changes don't show on the live site

Clear the cache of your caching plugin and your host. Then open the page in a private window.

***

## Still stuck?

Email the address on your Gumroad download page. Tell us your version (you'll find it on the **Plugins** screen), and send a link to the page if you can.
