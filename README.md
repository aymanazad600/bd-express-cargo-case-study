# BD Express Cargo

I built a Windows application for a courier business that ships between Canada and Bangladesh. Staff use the same booking to record payments, pack items into boxes and prepare documents for delivery.

**One order can travel in several boxes.** The person receiving a box needs to know exactly what is inside it. A receipt showing the whole order answers a different question.

![One booking for five shirts splits into three in box B1 and two in box B2.](assets/packing.svg)

## Follow a booking

Suppose a customer sends five shirts. Three fit in the first box and two go in the second.

| Where staff look | What they see | What they can check |
| --- | --- | --- |
| Booking | 5 shirts | What the customer handed over |
| Receipt | 5 shirts and the payment record | What the customer paid for |
| Box B1 | 3 shirts | What to unpack from the first box |
| Box B2 | 2 shirts | What should arrive separately |

If only B1 has arrived, staff can account for three shirts and trace the other two to B2. Printing the full order quantity on each box would have implied ten shirts.

## What I built

- **Booking and payment records.** Staff can look up customers, enter a booking and review payments and outstanding balances.
- **Packing and shipment tracking.** Staff can split a single item line across boxes and trace each packed quantity back to the order.
- **Document previews.** Receipts, customs documents and the Bangladesh handoff list use the same order information. Staff can adjust a preview without rewriting the booking.
- **English and Bangla screens.** Staff can switch the interface language while working with the same records.

## How I checked it

I ran 252 checks on fictional data and the Windows interface. For the split above, I verified that each handoff row showed its own quantity. I also checked updates on an isolated installation, including the backup step and whether the database stayed unchanged through the update.

The application uses **C# and .NET** for the workflow, **Avalonia** for the Windows interface and **SQLite** for local storage.

---

This case study uses a fictional shipment. The application, source code and business records are private.

[More projects by Ayman Azad](https://github.com/aymanazad600) · [LinkedIn](https://www.linkedin.com/in/ayman-azad-analytics/)
