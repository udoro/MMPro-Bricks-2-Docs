---
icon: list-tree
---

# WordPress Menus & Query Loops

Your menu can fill itself, from a WordPress menu or from your posts and categories. You can mix both with items you add yourself.

***

## WordPress menus

Use a menu from **Appearance > Menus**. Its links become menu items, and its sub-items become dropdowns.

1. Select the **DWC Nav**.
2. Turn on **Use WordPress Menu**.
3. Choose your menu in the **Menu** dropdown.

You keep editing the menu in WordPress. Your header changes with it.

### Your own items next to it

The elements you added inside the DWC Nav stay. **Position** decides the order:

* **Before** (the default): the WordPress items come first, then your own.
* **After**: your own come first, then the WordPress items.

With a button at the end of the menu, keep **Before**. The button has to be the last item for **CTA Button** to work.

**Example:** your WordPress menu has **Home**, **Services** and **Company**. In the DWC Nav you added a DWC Mega Menu called **Products** and a DWC Menu Item called **Get started**. Your visitors see:

**Home · Services · Company · Products · Get started**

### A WordPress menu in one dropdown

A **DWC Dropdown** has the same settings, in its **WordPress Menu** group. The WordPress items then fill only that dropdown.

### What you can't do with WordPress items

Add these as DWC elements next to your WordPress menu:

* mega menus
* badges
* a **Menu ID**
* **Visibility** and **Relocation**
* buttons

To change the text or link of a WordPress item, go to **Appearance > Menus**. You can't click it in the builder.

***

## Query loops

A query loop repeats an element for every result, for example for every category. These elements can do it: **DWC Menu Item**, **DWC Dropdown**, **DWC Mega Menu** and **DWC Tab**.

### Example: your latest posts in a dropdown

1. Add a **DWC Dropdown** and set its **Text** to `Blog`. Delete all **DWC Menu Items** inside it but one.
2. Select that DWC Menu Item and turn on **Query loop** at the top of the panel.
3. Click the icon next to **Query**. Set **Posts per page** to `5`. The **Type** is already **Posts**. Click the icon again to close the window.
4. Set the item's **Text** to `{post_title}`.
5. For its **Link**, choose **Dynamic data** and enter `{post_url}` in the field below it.

### Example: a tab for every product category

1. In a **DWC Tabbed Nav**, delete all tabs but one.
2. Select that **DWC Tab** and turn on **Query loop** at the top of the panel.
3. Click the icon next to **Query**. Set **Type** to **Terms** and choose **Product categories** in **Taxonomies**. Set **Parent** to `0`, so you only get the main categories.
4. Set the tab's **Text** to `{term_name}`.
5. Inside the tab, add a **Block** with a **Text link**. Turn on **Use query loop** on the Block.
6. In that query, set **Type** to **Terms** and choose **Product categories** again. Set **Parent** to `{term_id}`. You then get the subcategories of the tab's category.
7. Set the text of the Text link to `{term_name}`. For its link, choose **Dynamic data** and enter `{term_url}`.

Categories without products don't show. To show them too, turn on **Show empty** in the query.

### Posts or products in a mega menu

Inside a **DWC Mega Menu** or **DWC Tab**, you build a loop like anywhere in Bricks: on a Block or Div.
