# BD Express Cargo

**The receipt says five shirts. The first box contains three. Where are the other two?** I built a Windows application for a Canada–Bangladesh courier so staff can trace each item from the original booking to the box that carries it.

![A booking for five shirts splits into three shirts in B1 and two in B2.](assets/packing.svg)

## Follow a booking

The examples below come from the application’s document previews for a fictional shipment from Toronto to Dhaka.

### 1. What did the customer send?

Staff enter five cotton shirts once, each weighing 200 grams. The receipt records the full order and its payment status. It stays the same even if staff later move items between boxes.

![Customer receipt for five cotton shirts at 200 grams each, with the order total and outstanding balance.](assets/customer-receipt.png)

### 2. What went into each box?

At packing time, staff assign three shirts to B1 and two to B2. Both entries point back to the same item on the booking. The packing slip shows the weight of the shirts separately from the gross weight of each box.

![The customs packing slip lists 600 grams of shirts in B1 and 400 grams in B2, with each box’s gross weight in a separate column.](assets/packing-slip.png)

### 3. What should arrive in Dhaka?

The receiving team checks the **Packed Items** line for each box. If only B1 arrives, all three shirts in that box are accounted for. Staff can trace the other two to B2 before reporting anything missing.

![The Bangladesh handoff sheet pairs B1 with three shirts and B2 with two shirts for the same sample recipient.](assets/handoff-sheet.png)

## How I checked the quantities

I generated all three documents from the same sample data and checked that the two handoff quantities added up to the receipt total. I also tested what happens when a packed item can no longer be traced to a booking. The application blocks the handoff export until staff review the allocation.

I built the English and Bangla interface in **C# with .NET and Avalonia**. **SQLite** stores bookings, payments and shipment records locally. The software and business records remain private.

[Ayman Azad · All projects](https://github.com/aymanazad600)
