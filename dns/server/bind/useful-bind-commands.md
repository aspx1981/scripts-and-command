# BIND DNS permissions:
-      https://gitlab.isc.org/isc-projects/bind9/-/work_items/4728
named -C | grep allow

# BIND DNS check saved config:
-      https://gitlab.isc.org/isc-projects/bind9/-/work_items/4728
named-checkconf

# BIND DNS print saved config:
-      https://gitlab.isc.org/isc-projects/bind9/-/work_items/4728
named-checkconf -p
