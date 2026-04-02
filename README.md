# Restaurant Menu & Order Management System (Python Assignment - Part 2)

## Overview
This project is a basic Restaurant Management System built using core Python concepts like lists, dictionaries, and loops. It simulates how a restaurant manages its menu, customer orders, inventory, and sales data.



## Tasks Implemented

### Task 1 — Explore the Menu
- Displayed the full menu grouped by category (Starters, Mains, Desserts)
- Showed item availability status
- Calculated:
  - Total number of items
  - Number of available items
  - Most expensive item
  - Items priced below ₹150



### Task 2 — Cart Operations
- Created a cart system using a list of dictionaries
- Added items to cart with quantity handling
- Prevented duplicate entries (updated quantity instead)
- Handled:
  - Invalid items
  - Unavailable items
- Removed items from cart
- Generated final bill with:
  - Subtotal
  - GST (5%)
  - Total payable amount


### Task 3 — Inventory Tracker
- Used deep copy to create a backup of inventory
- Verified that backup remains unchanged after modifications
- Simulated order fulfilment by reducing stock
- Handled insufficient stock cases
- Displayed reorder alerts when stock falls below threshold



### Task 4 — Sales Log Analysis
- Calculated total revenue for each day
- Identified the best-selling day
- Found the most frequently ordered item
- Added a new day’s sales data dynamically
- Recomputed updated statistics
- Printed all orders using enumerate in a structured format


