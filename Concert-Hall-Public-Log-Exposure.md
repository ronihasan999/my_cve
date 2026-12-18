# Exploit Title: Code-Projects Concert Hall V1.0 - Stored/Reflected XSS and Missing CSRF Protection on Booking Endpoint

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The booking endpoint ajax_php/myConcert_Buy_Ticket.php accepts a
serverName field that is stored without sanitization and later rendered
in the client-side ticket/history views using jQuery's .html(), allowing
injected HTML/JavaScript to execute in the context of any user viewing
that booking or ticket history. The same endpoint performs a
state-changing action (creating a paid booking) using only a simple POST
request with no CSRF token, allowing a malicious third-party page to
submit bookings on behalf of a visiting user's session/browser.

# Steps to Reproduce (XSS):
1. Submit a booking via myConcert_Buy_Ticket.php with serverName set to:
   <img src=x onerror=alert(document.domain)>
2. View the booking/ticket history in the UI where serverName is
   rendered via .html().
3. Observe the injected script executes in the browser.

# Steps to Reproduce (CSRF):
1. Host an auto-submitting HTML form on an attacker-controlled page that
   POSTs to myConcert_Buy_Ticket.php with attacker-chosen booking details.
2. Have a victim visit the attacker's page while able to reach the
   target application.
3. Observe that a booking is created without any token or origin check,
   confirming the endpoint accepts cross-site requests.

# Impact:
XSS allows script execution against anyone who views affected
booking/ticket data. Missing CSRF protection allows a third-party site to
trigger unwanted bookings using a visiting user's browser/session
context.

# CWE: CWE-79 (Cross-Site Scripting), CWE-352 (Cross-Site Request Forgery)
Concert-Hall-Public-Log-Exposure.md

Krishna Kushwah
3:54 PM
# Exploit Title: Code-Projects Concert Hall V1.0 - Public Visitor Log and Directory Listing Exposure

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71

# Description:
The application writes visitor information (IP address, user-agent) to a
plaintext log file at recordText/myConcert.txt, which is served publicly
with no access restriction. Additionally, several application
directories (Classes/, ajax_php/, Sql_dump/, Library/) allow directory
listing, exposing the application's internal file structure and making
the raw SQL schema dump files directly downloadable.

# Steps to Reproduce:
1. Request: http://localhost/concert-hall/recordText/myConcert.txt
   Observe the plaintext visitor log (IP addresses, user-agents) is
   returned without authentication.
2. Request: http://localhost/concert-hall/Sql_dump/
   Observe a directory listing exposing the raw .sql schema/dump files,
   which can be downloaded directly.
3. Repeat for /Classes/, /ajax_php/, and /Library/ to confirm directory
   listing is enabled application-wide.

# Impact:
Exposure of visitor IP/user-agent history and the application's full
database schema (and potentially seed data) to any unauthenticated
visitor, aiding further attacks (e.g. crafting precise SQL injection
payloads using the exposed schema).

# CWE: CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor)
