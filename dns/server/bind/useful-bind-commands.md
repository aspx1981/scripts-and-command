# BIND DNS permissions:
-      https://gitlab.isc.org/isc-projects/bind9/-/work_items/4728
named -C | grep allow

# BIND DNS check saved config:
-      https://gitlab.isc.org/isc-projects/bind9/-/work_items/4728
named-checkconf

# BIND DNS print saved config:
-      https://gitlab.isc.org/isc-projects/bind9/-/work_items/4728
named-checkconf -p

tsig-keygen -a hmac-sha512 acme-update-key > /var/lib/bind/acme.key
chown root:bind /var/lib/bind/acme.key
chmod 640 /var/lib/bind/acme.key

