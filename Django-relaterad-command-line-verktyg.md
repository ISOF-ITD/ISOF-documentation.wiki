## Återstarta httpd
sudo /bin/systemctl restart httpd

## Httpd error log
tail /var/log/httpd/error_log

## Installera Python paket via pip
sudo /usr/bin/scl enable python27 "pip [args]"

T.ex. `sudo /usr/bin/scl enable python27 "pip install requests"`
