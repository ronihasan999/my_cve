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
