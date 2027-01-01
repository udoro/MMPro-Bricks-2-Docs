---
icon: table-list
---

# Tabbed Navigation

Tabs down the side, with the content of each tab next to them. You can use them in a mega menu, for example a shop menu with one tab per category, or on a page.

***

## The elements

```
DWC Tabbed Nav
├── DWC Tab List
│   ├── DWC Tab     "Phones"     its content goes inside the DWC Tab
│   ├── DWC Tab     "Laptops"
│   └── DWC Tab     "Audio"
└── DWC Tab Hero                 only for a Tabbed Hero on a page
```

A new **DWC Tabbed Nav** comes with a **DWC Tab List** and three **DWC Tabs** with sample content.

You style all tabs on the **DWC Tabbed Nav**, not on each tab.

***

## Tabs in a mega menu

1. Add a **DWC Mega Menu** and delete its sample content.
2. Select the DWC Mega Menu and add a **DWC Tabbed Nav**.
3. Select each **DWC Tab** and set its **Text**.
4. Replace the sample content inside each **DWC Tab** with your own. You can use any Bricks elements.
5. Need more tabs? Select the **DWC Tab List** and add a **DWC Tab**.

![Tabs in a mega menu](images/tabs-in-mega-menu.jpg)

On desktop, a tab opens when the mouse is over it. To open tabs with a click, set **Behaviour > Open Tabs On** to **Click** on the DWC Tabbed Nav.

In the mobile menu, tabs open like the submenus: they slide in, or they open in place. See [Submenus](mobile-menu.md#submenus).

For tabs inside a tab, add a **DWC Tabbed Nav** inside a **DWC Tab**.

### More options on a tab

| Setting | What it does |
| --- | --- |
| **Icon** | An icon before the tab's name. For a photo or logo, leave it empty and choose an **Image** in the **Icon** group. |
| **Link** | The name links to a page. The arrow still opens the tab. |
| **Menu ID** | A fixed name for [Open in Menu](open-in-menu.md) links. |

***

## Compact tabs in a mega menu

Only the tab list drops down. When the mouse is over a tab, its content opens next to it.

1. Build tabs in a mega menu, as above.
2. Select the **DWC Tabbed Nav** and turn on **Tabbed Hero**.
3. Optional: turn on **Match Dropdown Width**. The menu item is then as wide as the tab list.

***

## Tabbed Hero on a page

A hero section with tabs on one side and your hero content on the other. The mouse on a tab shows that tab's content over the hero. When the mouse leaves, the hero comes back.

![A Tabbed Hero on a page](images/tabbed-hero.jpg)

1. Open your page with Bricks and add a **DWC Tabbed Nav** to a section.
2. Select it and turn on **Tabbed Hero**.
3. Keep the DWC Tabbed Nav selected and add a **DWC Tab Hero**. In the Structure panel, it has to be next to the DWC Tab List, not inside it.
4. Put your hero content inside the DWC Tab Hero: a heading, a text, buttons.
5. Set the **Text** and the content of each **DWC Tab**.

The content of an open tab covers 80% of the hero. You can change that in **Content > Width**.

### On a phone

* The hero is below the tabs. To put it above them, set **Mobile > Hero Position** to **Above Tabs**.
* The tabs open in place, one below the other. For tabs that slide in instead, set **Mobile > Mobile Layout** to **Slide In**.
* To show the first tab open, set **Behaviour > Open First Tab On Mobile** to **Yes**. This works while the tabs open in place.

***

## Tabs on a page without a hero

Add a **DWC Tabbed Nav** to a section and leave **Tabbed Hero** off. The first tab is open from the start.

***

## Style the tabs

Select the **DWC Tabbed Nav**:

| Group | What it styles |
| --- | --- |
| **Layout** | Where the tabs sit, and how the content appears: **Fade in** or **Wipe**. |
| **Tab List** | Background and padding behind the tabs. |
| **Tabs** | Text, padding, and the background of the open tab. |
| **Arrow & Icon** | The arrow and the icon of each tab. |
| **Content** | Background, padding and width of the content. |
| **Divider** | A line between the tabs and the content. |
| **Bleed** | The background of the open tab runs into the content, so they look like one piece. It's on by default. |

**Tab List Width** and **Active Color** are at the top of the panel.

***

## Edit tabs in the builder

* Click a tab to show its content. It also shows when you select the **DWC Tab**, or anything inside it, in the Structure panel.
* To keep a tab open while you style something else, turn on **Show Content** on the **DWC Tab**. It only changes the builder.
