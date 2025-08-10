**Improvements for an E-commerce platform**

**IMPROVEMENT 1:  Adding "Recently viewed products" section**

CURRENT:

There is no section on the site showing products the user has recently viewed.

REQUESTED:

Add a **“Recently Viewed Products”** section to the lower part of key pages (e.g. homepage, product listing pages, product detail pages). It should be positioned just above the existing “All Products” and “Newest Products” categories.

This section should display a **horizontal scrollable list** of up to the **15 most recently viewed products**, showing each item’s image, name, price, and any applicable discounts.

The section should track and display products viewed by the user, regardless of whether they are logged in or not.

1. If the user is logged in → Save to the user’s account on the server  
     This allows cross-device tracking and a consistent experience.

2. If the user is *not* logged in →  Save locally on the device using localStorage or cookie  
   This gives guests a similar experience, but it's device- and browser-specific.

REASON:

This feature helps users quickly return to products they’ve previously explored, which supports comparison, decision-making, and especially benefits indecisive buyers.

 It’s particularly useful when users return to the site after a break or are browsing multiple items.

BONUS:

* Reduces bounce rate by encouraging further interaction  
* Enhances conversion rates by reminding users of items they’ve already shown interest in  
* Improves overall user experience and keeps users engaged longer on the site

**IMPROVEMENT 2: Remove "New products" and "All products" from the bottom section of the home page**

CURRENT:

At the bottom part of the page, there are repeated category suggestions such as "New Products" and "All Products" even though these options are already available in the top navigation. This repetition adds visual clutter and may overwhelm users.

REQUESTED:

Completely remove the ”New Products" and "All Products" sections from the bottom part of the homepage.

Instead, replace this area with:

* The “Recently Viewed Products” section (as detailed in Improvement 1\)

* Personalized product suggestions tailored to the user’s browsing and purchase history (already available on product page, to be improved in the future)

REASON:

Eliminates visual clutter, improves focus on more relevant content  and creates a cleaner, more intuitive user experience.

**IMPROVEMENT 3: Additional "Delete filters" buttons**

CURRENT:

There is currently only a single “Delete All Filters” button, which removes all active filters across all categories at once. This limits user control and can lead to frustration when they only want to remove one specific filter group. This button is located on the left side of the screen, at the top of the filter section, directly below the title “Filters.”

REQUESTED:

Keep the existing “Delete All Filters” button, but add individual “Remove Filters” options for each active filter category (e.g. brand, price, color, etc).

Each of these category-level “Remove Filters” buttons should:

* Be displayed at the top of the filter list, directly below the filter category name (e.g. under “Brand” or “Color”)

* Remove only the filters within that specific category, leaving the rest untouched.

REASON:

* Enhances usability and flexibility, especially during more complex product searches

* Reduces user effort by allowing targeted adjustments rather than forcing a full reset

* Helps users fine-tune results more efficiently by preserving helpful filters and discarding only the irrelevant ones

**IMPROVEMENT 4: Showing previous user search queries in the search bar**

CURRENT:

Currently, clicking on the search bar (visible on all pages: homepage, product page, cart, profile, etc) does not display any previously entered search queries. Users have to retype their searches manually every time.

REQUESTED:

Implement a dropdown feature that displays the user’s most recent search queries when the search bar is activated (clicked).

**Functionality details:**

* Show up to the last 8 search queries, listed chronologically (most recent first).

* Each entry should include a small “X” button next to it, allowing users to delete individual search terms from the list.

* The dropdown should appear immediately upon clicking into the search bar (before typing).

**Data storage:**

* If the user is logged in →  
    Store search history in the user’s account on the server, enabling cross-device consistency.

* If the user is not logged in →  
    Store search history locally on the device using localStorage or  cookies.  
    This ensures persistence across sessions on the same browser.

REASON:

* Improves usability by letting users quickly repeat or refine past searches

* Saves time and reduces effort, especially when comparing multiple products

* Avoids frustration if the user forgets what they previously searched for

* Creates a more personalized and efficient shopping experience


**IMPROVEMENT 5: Clearly indicate which products in the cart are unavailable**

CURRENT:

There is a generic error message that appears when a product becomes unavailable while in the cart: *“Please decrease the number of selected products so that you can proceed to payment.”*  
 This message does not clearly identify which product(s) are unavailable, leading to confusion and frustration for users.

REQUESTED:

Visually highlight the unavailable product(s) in the cart with clear cues to help users identify the issue:

Design related specifications:

* The product image and name should appear grayed-out

* A red warning message should appear above the product image and details:

   ❗ *“Please remove the unavailable product from your cart.”*

* Below the product price, display a clearly visible “Remove Product” button (re-using the existing functionality already implemented)

REASON:

* Improves clarity by visually distinguishing unavailable items

* Reduces confusion in the checkout process

* Minimizes user frustration

* Speeds up problem resolution, helping users proceed to checkout with minimal friction

