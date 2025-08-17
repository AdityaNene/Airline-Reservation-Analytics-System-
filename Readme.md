

-----------------------------------------------------------------------------------------------------------------------------------
# Airline Reservation System (MySQL)


#. Tools & Technologies Used:
- MySQL Workbench


### Flights
- `flight_id` (Primary Key)
- `flight_number` (Unique)
- `origin`
- `destination`
- `departure_time`
- `arrival_time`

### Customers
- `customer_id` (Primary Key)
- `name`
- `email` (Unique)
- `phone`

### Seats
- `seat_id` (Primary Key)
- `flight_id` (Foreign Key → Flights)
- `seat_number`
- `is_booked` (Boolean)

### Bookings
- `booking_id` (Primary Key)
- `customer_id` (Foreign Key → Customers)
- `flight_id` (Foreign Key → Flights)
- `seat_id` (Foreign Key → Seats)
- `booking_date` (Default: Current Timestamp)
- `status` (ENUM: 'Booked', 'Cancelled')

##  Data Normalization:
- All tables are normalized to **3NF**.
- Ensures no redundancy, with each non-key attribute fully functionally dependent on the primary key.

## . Sample Data:
- 2 Flights (`AI101`, `6E203`)
- 10 Customers with names and contact details
- 10 Seats (5 per flight)
- Sample booking and cancellation transaction

## . Views & Triggers:

### Views:
- **BookingSummary**: Combines bookings with customer, flight, and seat details.

### Triggers:
- **after_booking**: On new booking, updates corresponding seat to booked.
- **after_cancellation**: On cancellation, marks seat as available again.

##  Sample Queries:
- Search flights from Mumbai to Delhi:
  ```sql
  SELECT * FROM Flights WHERE origin = 'Mumbai' AND destination = 'Delhi';
  ```

- Check available seats for a flight:
  ```sql
  SELECT seat_number FROM Seats WHERE flight_id = 1 AND is_booked = FALSE;
  ```

- Insert a booking:
  ```sql
  INSERT INTO Bookings (customer_id, flight_id, seat_id)
  VALUES (1, 1, 1);
  ```

- Cancel a booking:
  ```sql
  UPDATE Bookings SET status = 'Cancelled' WHERE booking_id = 1;
  ```

- View booking summary:
  ```sql
  SELECT * FROM BookingSummary;
  
  ------------------------------------------------------------------------------------------------------------------------
  
