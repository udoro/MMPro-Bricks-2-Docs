---
icon: hand-pointer
---

# Open in Menu

A link or button anywhere on your site can open a menu in your header. For example, a "See all features" button that opens your Features mega menu.

* **On desktop**, the dropdown or mega menu opens. If the header is out of view, it comes back first.
* **On mobile and in Offcanvas Mode**, the mobile menu opens at that submenu.

There's nothing to turn on. It works on your live site, not in the builder.

***

## Open a menu with a link

In the link's URL field, type `#menu=` and then the name of the menu item.

| URL | What it opens |
| --- | --- |
| `#menu=features` | The **Features** dropdown or mega menu |
| `#menu=use-cases` | The **Use cases** dropdown |
| `#menu=shop/phones` | The **Shop** mega menu, on its **Phones** tab |
| `/pricing/#menu=docs` | The Pricing page. Once it has loaded, the **Docs** menu opens. |

You can use this in any link: a button, a text link, a DWC Menu Item, or a link in **Appearance > Menus**.

### What's the name?

It's the **Text** of the DWC Dropdown, DWC Mega Menu or DWC Tab, in small letters, with a dash between the words.

| Text | Name |
| --- | --- |
| Features | `features` |
| Use cases | `use-cases` |
| Shop & Gifts | `shop-gifts` |

For a tab or a nested dropdown, add its name after a slash: `resources/company` opens the **Company** dropdown inside **Resources**.

***

## Give a menu item a fixed name

When you change the text of a menu item, its name changes too, and old links stop working. To avoid that, set a **Menu ID** on the DWC Dropdown, DWC Mega Menu or DWC Tab, for example `features`. Your links can use that name, whatever the text says.

A Menu ID works on its own. If the **Phones** tab has the Menu ID `phones`, then `#menu=phones` opens the Shop mega menu on that tab.

***

## Open a menu from an element that isn't a link

Select the element, go to **Style > Attributes** and add an attribute with the name `data-open-in-menu`. Its value is the name of the menu item, for example `features`.

Use a link when you can. Visitors who use a keyboard can reach a link, but not a plain Div.

***

## For developers

```js
dwcMegaMenu.openInMenu('shop/phones'); // open a menu item
dwcMegaMenu.openMobileMenu();
dwcMegaMenu.closeMobileMenu();
```
