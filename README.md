# Tawla — طاولة

Restaurant table reservations: pick a day, a party size and a time, choose a table on a floor plan, and get a booking code. Front-desk view for the day's bookings, guest counts and occupancy.

Live: https://mostafaessamdev.github.io/tawla/

Single file, no build step, no server, no API keys, no network calls. Data stays in localStorage under `tawla:v1`. The restaurant, the guests and the seeded bookings are invented demo data, and the page says so.

## Inside index.html

- Table map with two zones and real capacities. A time slot is offered only when a table that fits the party is free for the 90 minutes the booking needs.
- Booking wizard: date, party, time, table, guest details, confirmation code.
- Admin panel (لوحة المطعم): the day's bookings, seated / no-show / cancelled, occupancy across the day.
- Print stylesheet for the reservation card.
