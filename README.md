# BD Express Cargo · From paper records to a Windows application

**How do you replace a courier’s paper records without changing the way customers book?** I built BD Express Cargo from scratch for a courier operating between Canada and Bangladesh. Customers still bring their items to us in person. Staff now use one application to record the booking, track payments, pack shipments and prepare delivery instructions.

![The Shipment screen shows two colour-coded orders on the left and the contents of their shared box on the right.](assets/shipment-workspace.png)

*The Shipment screen. Blue marks Maya’s order and pink marks Omar’s. The same colours follow their items into box B1 on the right.*

## What the paper process taught me

I started with the records the business already used. A customer needs a receipt for everything they handed over. The person packing a box needs to know what went inside it. The team opening that box in Bangladesh needs to know which items belong to each person.

Those lists can look quite different. **One box can carry several customers’ orders, and one order can travel in several boxes.** I designed the application to keep each item linked to its booking as staff pack it.

## Follow a booking

The names and orders below are fictional. The document excerpts come from the Windows application.

### At the counter in Canada

Maya brings in two scarves and a sweater for Nadia in Dhaka. A staff member enters both people’s details, lists the items and records the charges. The application assigns a booking number and produces a receipt.

![Receipt for booking CABD-00001 showing Maya’s two scarves and one sweater for Nadia, with ten Canadian dollars still due.](assets/booking.png)

*The receipt shows what Maya handed over and how much she owes. Staff can use the booking number to find the order when she pays.*

### Packing for the trip

A second customer, Omar, sends two books to Rafi in Sylhet. Staff pack both orders into the same box, labelled **B1**. The box travels as one shipment, but the two bookings stay separate.

During development, I added a way to enter the weight of a packed box once. I made that weight appear on both the list used at the border and the instructions sent to the receiving team. The items weigh **2 kg**. With packaging, the box weighs **2.3 kg**.

### Assigning the box to cargo

Staff select B1 in the list of unassigned boxes and add it to the Toronto–Bangladesh cargo record. The application counts the box once, even though it contains two orders.

![Cargo screen showing B1 assigned to a shipment with two orders and a total gross weight of 2.3 kg.](assets/cargo-workspace.png)

*The box has moved from the list on the left to the selected cargo on the right. Its status is still Preparing.*

### When the box arrives in Bangladesh

The team opens B1 and needs to answer one question. **Which items go to each person?**

![Two entries for box B1. Nadia in Dhaka receives two scarves and a sweater. Rafi in Sylhet receives two books.](assets/delivery.png)

*Read down the right column. Nadia gets the clothing and Rafi gets the books. The 2.3 kg on the left refers to the same box in both rows.*

## How the application evolved

| What staff needed | What I built |
| :--- | :--- |
| Find an order when a customer calls | Searchable orders with sender, recipient, item and payment details. |
| Work in English and Bangla | A language switch and a bilingual layout that fits smaller screens. |
| Correct a mistake after packing | A check that requires staff to unpack an item before deleting it from an order. |
| Keep track of shipping costs | Baggage and cargo costs that staff can review and edit from the expenses screen. |

I built the desktop application in **C# and .NET**, using **Avalonia** for the interface and **SQLite** for local records. I tested the workflow with fictional orders, including a split shipment where each box had to show only the items inside it. I also tested an update on an isolated installation and verified that the saved records survived it.

## What I plan to build next

- **Customer access** — a website and a mobile application.
- **Shared records** — a database that staff can use from multiple devices and locations.
- **Business accounts** — a way for small and medium-sized businesses to manage recurring shipments.
- **Marketing automation** — an agent to prepare marketing content for the courier.

The application, source code and customer records remain private.

[Ayman Azad · All projects](https://github.com/aymanazad600)
