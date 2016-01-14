Welcome to the openssl_test wiki!

#1. create new server.pem with create_cert.sh:
openssl req -x509 -sha256 -newkey rsa:2048 -keyout server.pem -out server.pem -days 1024 -nodes -subj '/CN=10.140.44.106' 

#2. start python https server with SSLServer.py

#3. get SSL cert info with get_cert.sh
openssl s_client -showcerts -connect 10.140.44.106:443 < /dev/null

#4. view download SSL cert info with view_openssl.sh

#5. find openssl cert folder : openssl version -d
[localhost@/opt/ssl/10.74.90.84]
$> openssl version -d
OPENSSLDIR: "/etc/pki/tls"

#6. cat ./10.140.44.106 >> /etc/pki/tls/certs/ca-bundle.crt 

#7. curl -v -G https://10.140.44.106