# EventHive

I used PostgreSQL to keep track of event bookings, available seats and ticket sales.

I made three tables. Each one has an id (integer, primary key), created_at and updated_at (timestamptz).

- users has name, email, password and role (text). Each email is unique.
- events has title, description, category and location (text), date (timestamptz), total_seats, available_seats and organizer_id (integer), and price (numeric(10,2)).
- bookings has event_id, attendee_id and tickets_booked (integer), total_price (numeric(12,2)) and status (text).

One organizer can run many events. A user can book several events and each event can have many attendees. I gave each booking a seperate id because the same person can book the same event twice.

Cancelling a booking frees up the seats. I kept the cancelled bookings so I could still show them in the booking history.

Here’s what I used the four queries for.

1. I joined the three tables to show who booked which event.
2. I used NOT EXISTS to find events with no bookings. Cloud Basics had a cancellation, so it still had booking history.
3. I used WHERE to find tech events with seats left that start on or after 9 AM on 1 February 2027 in Dhaka.
4. I grouped confirmed bookings by event and used HAVING to show tickets sold and revenue for events with more than two bookings.

I learned why it matters to save the booking total. When the ticket price changed for SQL Bootcamp, the earlier bookings still showed what people actually paid.

ERD

<https://viewer.diagrams.net/?lightbox=1&viewer-ui=modern&title=EventHive.drawio#R7Vvhc6I6EP9rmLYf7BBQ1I/W2rub6/XuXtt57z51IkRkGggvxKr3178NBAFRS6v2+ijOtJKFbDa/3ZDfLqiZQ3/xieNw+o05hGqG7nLP0cxLzTB0+ANBiF1SEvztOWKaSJHVNbITn4nnTkVyxtJVjzG2H13OZoHSrBnmJP7IY3OkmUPOmEiO/MWQUGnImhmacbXlApSOzkkgKvaZRYRH5X5KVSSWVM15KnwKR0gzL6IQ217gQkvPWncsBEGrDZL51BPkFsSy6xwwBRl7InxC2RwkEw8sMC9AIDwb0wH13ADEQiq4wKpFyURI5YKzRzJklPHYDDP5wBmpJSdXMIKcBSIn1+MPyJMJPWE6Iyn2FpVDCDyGOebnav07k064mCe+HbQtPVxAe8y4Q3jLZpTiMIJrB9lhPG4r8n5LMerE1wuyEC01oUE8oZVqOHLVd2IEL0mmYBPoB3iDglVGXssGq6cq8AZmr2yFDR4mXM4lF4kDwImQ0iRk95LBKl4SGyGspJlFw6WQb5rfTluNPMJxKAyQHF+PGIVYlSFsjsfjHQg6G0cIseNAdLaSeBqgxJOpZ5HZ3jRJOWA2GWfTUOpCWC+GfvP9Tv6/v76Grx9f49UFOHtiuVNNDYAKsE8qQiXDcA2remNDfOzR14Oj3998+Xk/qjtKIY6iOZiyB1CnUxxNzw4PVOddAcUZ3WOp6Zejq8H9tRScYCFI4BBykvYcr6AZfh4N5f3rNBlN/3IjG/keQ6mBcRcHsEvwk7OzugeozQkWxHnAoir6nk8igf1Q/N7uhIDNT2sP3Sx03g90UpgwvVQe80EgoWSR47yKJX8izCeCwwauT3NE3ugphj/PaD+ww0Sm1JiquVRakZW0cZQI3JXqAjOHA0XONxP1MWOP4IGGqzdcvSpXz0KmoesNXZcLVu3jD/sgdvW19sz9CcKhwWgnRrAdPBIRPch7DNkDqVNtZGi9vjboQAPVnhIJJjB9CLlnVyXzwcwncPkpgr1kaJztxE+vfRYE7FDMosPkQTYLJh73ibMrEUoHTFOhfKc4F7JxYANTA0GTCzW50AfKhUzUfjYXsnSrkAz12gfJheINusmEmkyoaiaUBkyTBzV5kFzWaf2yIfnPkHxBm+c7W8BxSGRzLxQeCxqItvBFoDwu48sGny0hBPjsTQfrDRFlEETNEnumoBBBXhbtU4QxLAgtOKn6HKWS8M5qoU/Yo5JE7w0emK0LFv9b+aL28L2qhKX/mRJWU0RpiijvtIjSNp5/oIxQ+tQ5faTc7h2kjAJpUNKDOOmbrWh7UYXNuE1KL43mai1Sy61qBiyQmTlZeOIfWXE576jWL1V/AfV8mTslm+m5UvnEiD9J+ZeLAedxRWb0l48D53syUOBkYkjs2B37hoPlyi3QzyVivXpU9g0nFOjGUxGNTTDHXWFIvMxdEDKvqPkHSzYM5UnDKr4bYHZKr+eu9UBtZOzuAgeJGZnLV/OpFAXSmW8UBigfBOeoj9r9QigUAuHc6Jq9/vHDIf9ixR4B8dLy5esgz1c+Ky69IuZGt2/lMUdFzM1up6fXEXOkVykXx+lDVs5d1R3Xq76+5zg0LT3expXHS9TZUd8t4qlcVCrupnWp6HUvJ5Xr8f3iTtLto8LNxDAPg635P8DWx4+Hw7XbK+Da0fvFDbp7mHe+0lfH3jWwnNgEFuuxsEV6r1MMWv1g7GfDPWHFiXIzRFumJp90BAGxExqY/73N2q35Go8J3c9Fsq2UIuWFijdOZXHrOTJT4h4tVHx410pnl6pgk0lExCbYX8ZAAHNUzRM3dfDEix1R8oN1HD9IPrdhSWQEsVkT665AR3QFquiKj7koWqj3Nq6IKfeGZZFj8c26aL3VwohRR1W98UH3i+OsDGhmv05OLs9+L22O/gM=>

Viva video

<https://drive.google.com/drive/folders/1hFwUceBDtJIYjMGjST-xwAraQ2YN9uaU?usp=sharing>
