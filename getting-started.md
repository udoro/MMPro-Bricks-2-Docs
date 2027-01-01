---
icon: desktop-arrow-down
---

# Installation & Getting Started

## Before you start

You need:

* **Bricks 2.4 or newer**
* WordPress 6.5 or newer
* PHP 7.4 or newer

***

## Install the plugin

Do both steps, in this order.

### Step 1: Upload the plugin

1. Download the plugin's zip file from your Gumroad download page. Don't unzip it.
2. In WordPress, go to **Plugins > Add New Plugin** and click **Upload Plugin**.
3. Choose the zip file, click **Install Now**, then **Activate**.

### Step 2: Activate your license key

1. Go to **Bricks > Mega Menu Pro**.
2. Paste your key into the **Your key** field and click **Activate**.

![The Mega Menu Pro page in WordPress, with the field for the license key](images/license.jpg)

You'll find your key at the top of your Gumroad download page. If you're an All Access member, it's on the **CUSTOMER SUPPORT** page. Until you activate it, the DWC elements are locked in the builder. See [License & Updates](license-and-updates.md).

***

## Make your first header

### Step 1: Create a header template

1. Go to **Bricks > Templates** and click **Add New Template**.
2. Give it a title, for example `My Header`.
3. Under **Template type**, choose **Header**.
4. Click **Publish**, then **Edit with Bricks**.

### Step 2: Fill it

Choose one of these two ways.

**With the sample menu**

1. In the elements panel on the left, scroll down to **Mega Menu Pro**.
2. Click **DWC Header**.

![A new DWC Header with its sample menu in the Bricks builder](images/sample-header.jpg)

You get a complete header. It has one of each kind of menu, so you can see how they're built:

```
DWC Header
└── DWC Menu Row
    ├── DWC Logo
    ├── DWC Nav
    │   ├── DWC Mega Menu       "Products"      cards with icons
    │   ├── DWC Mega Menu       "Solutions"     three tabs
    │   ├── DWC Dropdown        "Resources"     Blog, Guides, Help center
    │   │   └── DWC Dropdown    "Company"       About, Careers, Contact
    │   ├── DWC Menu Item       "Pricing"       with a "New" badge
    │   └── DWC Menu Item       "Get started"   a button
    └── DWC Mobile Toggle
```

Change the texts and links, and delete what you don't need. **Get started** is a button because **CTA Button** on the **DWC Nav** is set to **Last Item**. Don't want a button? Set it to **None**.

**With one of our headers**

If your key includes the demo headers, you can start from a finished design. See [Templates](templates.md#start-from-a-complete-header).

### Step 3: Choose where it shows

1. Click the **Settings** icon (the gear) in the toolbar at the top.
2. Open **Template settings**, then **Conditions**, and click **Add condition**.
3. Choose **Entire website** to show the header everywhere. To try it on one page first, choose **Individual** and pick that page.
4. Click the save icon at the top right.

{% hint style="warning" %}
**Do you already have a header for the entire website?** Then set its status to **Draft** in **Bricks > Templates** when the new one is ready, so only one of them is in use.
{% endhint %}

### Step 4: Look at your site

Open your site. On a large screen, the menu sits in a row with your logo. At 1200px and below, it becomes a menu button that opens the mobile menu.

***

## Next steps

Pick what you need. The order doesn't matter.

* **Your logo:** select the **DWC Logo** and choose an image or an SVG.
* **Your links:** select a **DWC Menu Item** and set its **Text** and **Link**. See [Building the Header](building-the-header.md).
* **A mega menu:** build your own, or start with a template. See [Mega Menus & Dropdowns](mega-menus-and-dropdowns.md) and [Templates](templates.md).
* **The phone menu:** see [Mobile Menu](mobile-menu.md).
* **A sticky header:** see [Sticky & Overlay Header](sticky-and-overlay.md).
