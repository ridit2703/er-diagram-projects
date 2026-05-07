# Comic Con Parking System – ER Diagram

## Entities

### User
- Stores attendee account details including name, email, phone number, and login credentials.

### Vehicle
- Maintains vehicle information registered by users including license plate and vehicle category.

### Vehicle_Category
- Defines different vehicle types such as car, bike, VIP vehicle, or electric vehicle.

### Parking_Spot
- Represents individual parking spots with details like zone, level, and assigned category.

### Parking_Spot_Category
- Defines parking spot types and reserved parking availability.

### Parking_Ticket
- Generates and stores parking tickets issued to vehicles during entry.

### Parking
- Tracks active and completed parking sessions including entry time, exit time, assigned spot, and parking status.

### Payment
- Stores parking payment details including amount, payment method, payment status, and payment timestamp.

---

# Short Explanation

This ER diagram models a Comic Con Parking System designed to manage vehicle parking operations efficiently during large-scale events.

Users can register their vehicles in the system, where each vehicle belongs to a specific vehicle category. The parking facility contains multiple parking spots organized by zones, levels, and spot categories.

When a vehicle enters the parking area, a parking ticket is generated and linked to a parking session in the `Parking` entity. The system tracks vehicle entry and exit times along with the assigned parking spot and parking status.

After completing the parking session, payment details are stored in the `Payment` entity for billing and transaction tracking.

Overall, the system supports vehicle registration, ticket generation, parking management, parking spot allocation, and payment processing in a scalable and organized manner.