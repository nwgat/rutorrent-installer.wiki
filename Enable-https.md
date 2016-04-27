* `su rtorrent`
* `cd $HOME/.caddy`
* `openssl req -new -newkey rsa:4096 -sha256 -days 365 -nodes -x509 -keyout $HOME/.caddy/cert.key -out $HOME/.caddy/cert.crt -subj "/C=GB/ST=rutorrent/L=rutorrent/O=rutorrent/OU=rutorrent/CN=rutorrent"`
* `nano Caddyfile` (change 80 to 443) 
* add `tls /home/rtorrent/.caddy/cert.crt /home/rtorrent/.caddy/cert.key` under rewrite line