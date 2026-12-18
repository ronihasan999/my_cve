# Exploit Title: Code-Projects Concert Hall V1.0 - Blind SQL Injection (Buy Ticket Endpoint)

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The AJAX endpoint ajax_php/myConcert_Buy_Ticket.php performs a database
lookup to check seat/event/venue availability before inserting a booking.
The lookup query concatenates the serverTicketPlace, serverVenue,
serverEvent, and serverDate POST parameters directly into the SQL
statement without parameterization. While the application does not
reflect query output directly in the response, differences in response
timing confirm the parameters are injectable (blind SQL injection).

# Steps to Reproduce:
1. Send a POST request to:
   http://localhost/concert-hall/ajax_php/myConcert_Buy_Ticket.php
2. Set serverTicketPlace to a baseline valid value and record the normal
   response time.
3. Replace serverTicketPlace with a time-based payload:
   1' AND (SELECT 1 FROM (SELECT SLEEP(5))a)-- -
   (keep all other required POST fields populated with valid values)
4. Observe a ~5 second delay in the HTTP response compared to the
   baseline, confirming the parameter is interpreted as SQL rather than
   sanitized input.
5. Repeat with serverVenue, serverEvent, and serverDate individually to
   confirm each is independently injectable.

# Impact:
An unauthenticated attacker can use time-based blind SQL injection
against the booking-check query to extract data from the backend
database one bit/character at a time (e.g. via SUBSTRING + SLEEP
payloads), without needing any query output to be reflected.

# CWE: CWE-89 (SQL Injection)
