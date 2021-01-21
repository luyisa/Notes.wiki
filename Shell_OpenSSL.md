
- Generate Certificate Chain
```
openssl genpkey -algorithm ED25519 > root.key
openssl req -new -x509 -extensions v3_ca -days 300 -out root.crt -key root.key -config ca.cnf
openssl genpkey -algorithm ED25519 > server.key
openssl req -new -out server.csr -key server.key -config server.cnf
cat server.crt root.crt >myTest.pem
openssl verify -CAfile myTest.pem server.crt
```

***
- Base64 encode & decode
```
openssl base64 -in cert-server.pem
base64 -in cert-server.pem
base64 -D -in test.txt
```

***
- Shell commands

```
# read cert -> base64 cert > replace break line mark
rootcert=`echo $(base64 certs/cert-root.pem)|sed 's/ //g'`

#replace strings 
sed -i "s/#ca_rootcert#/$rootcert/g" Dockerfile
```

***
