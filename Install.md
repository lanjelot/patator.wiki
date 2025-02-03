# INSTALL

## Dependencies (best tested versions)

|          | Required for | URL | Version |
| -------- | ------- | -------- | ------- |
paramiko         | SSH            | http://www.lag.net/paramiko/                       |   2.7.1 |
pycurl           | HTTP           | http://pycurl.sourceforge.net/                     |  7.43.0 |
libcurl          | HTTP           | https://curl.haxx.se/                              |  7.58.0 |
ajpy             | AJP            | https://github.com/hypn0s/AJPy/                    |   0.0.4 |
openldap         | LDAP           | http://www.openldap.org/                           |  2.4.45 |
impacket         | SMB, MSSQL     | https://github.com/CoreSecurity/impacket           |  0.9.20 |
pyOpenSSL        | impacket       | https://pyopenssl.org/                             |  19.1.0 |
cx_Oracle        | Oracle         | http://cx-oracle.sourceforge.net/                  |   7.3.0 |
mysqlclient      | MySQL          | https://github.com/PyMySQL/mysqlclient-python      |   1.4.6 |
xfreerdp         | RDP (NLA)      | https://github.com/FreeRDP/FreeRDP/                |   1.2.0 |
psycopg          | PostgreSQL     | http://initd.org/psycopg/                          |   2.8.4 |
pycrypto         | VNC, impacket  | http://www.dlitz.net/software/pycrypto/            |   2.6.1 |
dnspython        | DNS            | http://www.dnspython.org/                          |  1.16.0 |
IPy              | NET keyword    | https://github.com/haypo/python-ipy                |     1.0 |
pysnmp           | SNMP           | http://pysnmp.sourceforge.net/                     |  4.4.12 |
pyasn1           | SNMP, impacket | http://sourceforge.net/projects/pyasn1/            |   0.4.8 |
ike-scan         | IKE            | http://www.nta-monitor.com/tools-resources/        |     1.9 |
unzip            | ZIP passwords  | http://www.info-zip.org/                           |     6.0 |
Java             | keystore files | http://www.oracle.com/technetwork/java/javase/     |       6 |
pysqlcipher3     | SQLCipher      | https://github.com/rigglemania/pysqlcipher3        |   1.0.3 |
python           |                | http://www.python.org/                             |     3.6 |


## Shortcuts (optional)
```
# ln -s path/to/patator.py /usr/local/bin/ftp_login
# ln -s path/to/patator.py /usr/local/bin/http_fuzz
...
```