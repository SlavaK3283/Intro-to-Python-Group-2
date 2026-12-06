<!-- GS - 12/6/26 -->

# Restaurant Online Ordering System — User Guide

Running the program displays a main menu with **7 options** for browsing the menu, managing your cart, and completing your order.

---

## Main Menu Overview

| Option | Action | Description |
| :--- | :--- | :--- |
| **1** | View Full Menu | Displays the complete restaurant menu for reference while ordering. |
| **2** | View Menu by Category | Filters the menu by entering a category letter code (e.g., `E` for Entree). |
| **3** | Add Item to Cart | Adds a menu item and specified quantity to your cart using its item code. |
| **4** | Update Item Quantity | Changes the total quantity of an item already in your cart (or removes it with `0`). |
| **5** | Subtract Item from Cart | Removes a specific quantity of an item from your cart and shows the remaining count. |
| **6** | Add a Drink (Creative Feature) | Prompts you to add a drink using a provided code, or press `S` to skip. |
| **7** | Exit Program | Ends the program. |

---

## How to Use Each Option

### 1. View the Entire Menu
* Select **`1`** to display all available items on the restaurant menu along with their item codes.
* Use this list as a reference when selecting items to add to your cart.

### 2. View the Menu by Category
* Select **`2`** to browse a specific section of the menu.
* Enter the letter(s) corresponding to your desired category when prompted.
  * **Example:** Input `E` to view **Entrees**.

### 3. Add an Item to Your Cart
* Select **`3`** to add a new item to your order.
* **Step 1 — Enter Item Code:** Type the code associated with the item you want.
  * **Example:** `D1` corresponds to **Coca Cola**. Inputting `D1` selects Coca Cola.
* **Step 2 — Enter Quantity:** When prompted for how many you would like, type any number representing your desired quantity.

### 4. Change the Quantity of an Item in Your Cart
* Select **`4`** to adjust the amount of an item that is already in your cart.
* Enter the item's code (such as `D1`) and type the new total quantity you want:
  * **Decrease quantity:** If you added `2` Coca Colas (`D1`) but only want `1`, enter `1`.
  * **Increase quantity:** Enter a higher number to add more of that item.
  * **Remove item completely:** Enter `0` to delete the item from your cart.

### 5. Subtract Items from Your Cart
* Select **`5`** to reduce the count of a specific item in your cart.
* Type in the item's code, then enter the number of units you want to remove.
* The program will update your cart and display how many of that item remain.

### 6. Drink Suggestion (Creative Feature)
* Select **`6`** to use the creative feature, which asks if you would like to add a drink to your order.
* **To add a drink:** Type in one of the provided drink codes.
* **To skip:** Press `S` to decline and return without adding a drink.

### 7. End the Program
* Select **`7`** to exit and close the ordering program.
