# EventHive — Event Booking System

## Project Overview

EventHive is a PostgreSQL database project for managing users, events, and ticket bookings. It stores event details and booking history, tracks available seats, and answers questions about bookings and ticket revenue.

The project demonstrates relational database design, primary and foreign keys, constraints, joins, filtering, and aggregation.

## Submission Links

- **GitHub repository:** [https://github.com/ashrafulislamrobin/N-II-A-III](YOUR_REPOSITORY_URL)
- **ERD diagram:** [https://drawsql.app/teams/ashrafulislamrobin/diagrams/eventhive-database-design-sql-queries](https://drawsql.app/teams/ashrafulislamrobin/diagrams/eventhive-database-design-sql-queries)
- **Viva video:** [https://drive.google.com/drive/folders/18fqq-TaWgy4HAmMEVoD9gfMPBNpAGQI6?usp=sharing](https://drive.google.com/drive/folders/18fqq-TaWgy4HAmMEVoD9gfMPBNpAGQI6?usp=sharing)

---

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- Both attendees and organizers can book tickets, but organizers cannot book their own events.
- A user can make multiple bookings for the same event.
- Event titles are not unique; different events can share a title.
- A booking stores its total price at the time of booking. Later changes to the ticket price do not change earlier totals.
- Cancelled bookings remain in the booking history and their seats become available again.
- Cancelled bookings are excluded from ticket sales and revenue.
- Every table has automatically populated `created_at` and `updated_at` timestamps. The `updated_at` value changes when a row is updated.
- Passwords are stored as hashes, not plain text.

---

## Database Tables

### Users Table

Stores attendee and organizer accounts.

**Attributes:**
- `id` — primary key, automatically generated
- `name` — required
- `email` — required and unique
- `password` — required password hash
- `role` — `attendee` or `organizer`; defaults to `attendee`
- `created_at`, `updated_at` — timestamps

### Events Table

Stores events and their organizer, capacity, and ticket price.

**Attributes:**
- `id` — primary key, automatically generated
- `title`, `description`, `category` — required event details
- `date` — required date and time with time zone
- `location` — required
- `total_seats` — positive event capacity
- `available_seats` — between zero and total capacity
- `price` — non-negative price per ticket, with two decimal places
- `organizer_id` — foreign key referencing `users.id`
- `created_at`, `updated_at` — timestamps

### Bookings Table

Stores booking records, ticket quantities, historical totals, and statuses.

**Attributes:**
- `id` — primary key, automatically generated
- `event_id` — foreign key referencing `events.id`
- `attendee_id` — foreign key referencing `users.id`
- `tickets_booked` — at least one ticket
- `total_price` — ticket quantity multiplied by the price at booking time
- `status` — `confirmed` or `cancelled`; defaults to `confirmed`
- `created_at`, `updated_at` — timestamps

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking belongs to one event. |
| Users ↔ Events | M:N | M:N | A user can book many events, and an event can have many users. The `bookings` table connects them. |

---

---

## queries.sql Explanation

The four PostgreSQL queries are in `queries.sql`, in assignment order.

### Query 1: INNER JOIN

Shows every booking with the attendee's name and event title, including cancelled bookings. It joins all three tables and sorts by booking ID.

### Query 2: NOT EXISTS

Finds events that have never received a booking. An event with only cancelled bookings still has booking history and is not included.

### Query 3: WHERE

Finds tech events with available seats that start on or after **1 February 2027 at 09:00 in Dhaka**. Results are sorted by event time and then event ID.

### Query 4: GROUP BY and HAVING

Reports events with more than two confirmed bookings. It shows the confirmed booking count, tickets sold, and revenue, ordered by revenue and then event ID. Events with the same title remain separate because they are grouped by event ID.

---

## Key Features

- Three related tables with primary keys, foreign keys, and constraints
- Booking history retained after cancellation
- Seat availability and historical booking totals
- Four reports using joins, `NOT EXISTS`, filtering, and aggregation
- Sample data for checking the reports

---


---

## Conclusion

EventHive demonstrates how users, events, and bookings can be modeled in PostgreSQL and queried to produce useful booking and revenue reports.
