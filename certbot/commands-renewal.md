-      manual no interactive no update key
certbot certonly --manual --agree-tos --preferred-challenges dns-01 --key-type rsa --rsa-key-size 4096 -d domain.net  --expand -d sub.domain.net  
-      dynamic update no interactive no update key
certbot certonly --agree-tos --dns-rfc2136 --dns-rfc2136-credentials /etc/letsencrypt/secrets/rfc2136.ini --key-type rsa --rsa-key-size 4096 --reuse-key -d *.domain.net  ## --expand -d sub.domain.net
