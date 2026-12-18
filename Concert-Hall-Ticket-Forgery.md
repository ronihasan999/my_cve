# Exploit Title: Code-Projects Concert Hall V1.0 - Ticket Forgery via Unauthenticated PDF Generator

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The ticket PDF generator at ajax_php/myConcert_DownLoad_PDF.php builds a
ticket entirely from client-supplied GET parameters
(serverVenue, serverDateNormal, serverEvent, serverName, serverEmail,
serverStartTime, serverTicketPlace, serverPrice, serverUUID) with no
server-side verification that a matching paid booking actually exists in
the database. Because the ticket's validity is never cross-checked
against a database record, an attacker can generate a visually valid
ticket PDF for any event, seat, and price of their choosing without ever
completing (or paying for) a booking.

# Steps to Reproduce:
1. Identify any valid venue/event/date/seat combination from the public
   events listing.
2. Without ever submitting a booking via myConcert_Buy_Ticket.php, send a
   GET request directly to:
   http://localhost/concert-hall/ajax_php/myConcert_DownLoad_PDF.php
   with all required parameters set to attacker-chosen values (e.g. an
   arbitrary serverTicketPlace, serverPrice=0, and a freshly generated
   serverUUID).
3. The server returns a fully formed PDF ticket for an event/seat that
   was never actually booked or paid for.

# Impact:
Anyone can generate a convincing forged ticket for any event/seat without
payment or a real booking, since the PDF is never checked against an
actual database record of a paid booking.

# CWE: CWE-345 (Insufficient Verification of Data Authenticity)
