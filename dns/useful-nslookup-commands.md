# Zone transfer test:
-     get authoritative NS
nslookup -type=ns domain.com \
-     open nslookup
nslookup\
-     connect authoritative NS
server ns1.domain.com\
-     request all type records
set type=any\
-     list zone
ls -d domain.com
