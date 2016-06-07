
### How to report bugs ###

Needed info:
  1. testssl version from the banner (testssl.sh -b 2>/dev/null | head -4 | tail -1)
  1. target IP
  1. testssl.sh command line
  1. openssl version used (testssl.sh -b 2>/dev/null | head -16 | tail -3)

Internal IPs are not useful as the bug likely can't be reproduced. 

If you don't want to publicly tell your IP that's fine. ``grep SWCONTACT testssl.sh`` will give you my mail address. Please file a bug @ github anyway, omit the IP address.