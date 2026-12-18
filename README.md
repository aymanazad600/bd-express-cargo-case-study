# BD Express Cargo · From paper records to a Windows application

**Two customers’ orders can travel in one box. How does the team in Bangladesh know who gets what?**

I built a Windows application from scratch for a Canada–Bangladesh courier. Customers still book in person. I replaced the paper records behind the counter with a system that links each item to its sender, recipient and shipping box.

**[Try the interactive demo →](https://aymanazad600.github.io/bd-express-cargo-case-study/)** · Pack two sample orders, assign boxes to cargo and see what each recipient gets.

## Follow a booking

Maya brings two scarves and a sweater to the counter in Toronto. She wants them delivered to Nadia in Dhaka. Staff enter both sets of contact details in **New Booking**, then enter the weight and rate. The application calculates the charge.

![New Booking in English with Maya as the sender, Nadia as the recipient and a one-kilogram booking at CAD 10 per kilogram.](assets/new-booking.png)

*The total is CAD 10. Maya hasn’t paid yet, so the amount paid is zero. All examples use fictional bookings.*

<details>
<summary><strong>See the same booking in English and Bangla</strong></summary>

Staff can switch languages without re-entering the booking. The bilingual view pairs each English label with its Bangla translation.

![The same order with English and Bangla labels for contacts, charges and payment.](assets/new-booking-bilingual.png)

</details>

### From booking to receipt

When staff save the booking, the application assigns **CABD-00001**. They add the individual items under Orders and generate a receipt. The same number lets them find the order when Maya pays.

![Maya’s receipt lists two scarves, one sweater and a balance of CAD 10.](assets/booking.png)

### Two orders, one box

Omar brings in two books for Rafi in Sylhet. Staff pack both orders into box **B1**. I kept each item linked to its original booking so the receiving team can separate the orders again.

![Shipment shows Maya’s and Omar’s orders on the left and the contents of box B1 on the right.](assets/shipment-workspace.png)

*Follow the colours into B1 on the right. Blue marks Maya’s clothing and pink marks Omar’s books.*

### Preparing the shipment

The items weigh **2 kg**. With packaging, B1 weighs **2.3 kg**. Staff enter that weight once and assign B1 to the Toronto–Bangladesh cargo record.

![Cargo shows one assigned box, two orders and a total weight of 2.3 kg.](assets/cargo-workspace.png)

*The cargo record counts the box once, even though it contains two orders.*

### Who receives what?

When the team opens B1 in Bangladesh, the delivery list separates its contents by recipient. Nadia gets the clothing in Dhaka. Rafi gets the books in Sylhet.

![The delivery list groups the contents of B1 by recipient and destination.](assets/delivery.png)

*The same booking details now serve two purposes. Maya’s receipt shows what she sent. The delivery list tells staff what to give each recipient.*

<details>
<summary><strong>Implementation and testing</strong></summary>

I built the interface with **C#, .NET and Avalonia** and used **SQLite** for local storage. An order can span several boxes, so the application records how many units of each item go into each box. Staff must unpack an item before deleting it from the order.

I tested both directions with fictional data. Two orders shared one box in the example above. In a separate test, I split five units between two boxes and verified that the delivery list showed three in one box and two in the other. I also tested an update on an isolated installation and verified that it preserved the saved records.

</details>

## What I plan to build next

- **Customer access** — a website and a mobile application.
- **Shared records** — a database that staff can use from multiple devices and locations.
- **Business accounts** — a way for small and medium-sized businesses to manage recurring shipments.
- **Marketing automation** — an agent to prepare marketing content for the courier.

The application, source code and customer records remain private.

[Ayman Azad · All projects](https://github.com/aymanazad600)
