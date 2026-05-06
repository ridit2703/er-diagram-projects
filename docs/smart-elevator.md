# Elevator Control System – ER Diagram

## Entities

- **Building**
  - Stores building details such as name, address, and total number of floors.

- **Floor**
  - Represents individual floors within a building.

- **Elevator**
  - Contains elevator details including current status, capacity, and operating state.

- **Elevator_Floor_Map**
  - Defines which floors are accessible by each elevator.

- **Floor_Request**
  - Records elevator requests made from specific floors.

- **Ride_Assignment**
  - Assigns floor requests to available elevators for service.

- **Ride_Log**
  - Stores completed ride history including start floor, end floor, and travel time.

- **Maintenance**
  - Tracks elevator maintenance activities and issue reports.

---

## Short Explanation

This ER diagram models an Elevator Control System designed to manage elevator operations in a multi-floor building. It defines the relationship between buildings, floors, and elevators, along with how elevators serve specific floors through mapping.

When a user places a request from a floor, it is recorded in the `Floor_Request` entity and assigned to an available elevator via `Ride_Assignment`. Completed trips are stored in `Ride_Log` for tracking and analysis.

The system also includes a `Maintenance` module to manage service records and issue tracking, ensuring reliability and safe operation.

Overall, the design supports efficient request handling, ride scheduling, tracking, and maintenance in a structured and scalable manner.