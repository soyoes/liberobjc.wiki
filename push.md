## Configuration

1: keychain->[Keychain access]->[Certificates Assistants]->[Request ...]->{email:YOURs, name:APPNAME}->\[save to disk\] (F1.csr)
  * DON'T through away F1.csr, it can be used while renew a year later.

2: keychain->keys->[APPNAME:private key]->right click->save as myapp.p12 (F2.p12)
  * YOU MUST specify a password of at least 4 bit !!!!

3: dev center->certificates->[Identifiers]->App IDs-> [+] button

4: enable Push -> [Create Certificate...] -> [continue] -> upload the file of #1 (F1.csr) -> [Generate] -> [Download] => you got a "aps_development.cer" file (F3.cer)

5: make PEM file with your F3.cer, u will get a (F4.pem)
```Bash
openssl x509 -in aps_development.cer -inform der -out myapp_cert.pem
```

6: make PEM file with your P2.p12, u will get a (F5.pem)
```Bash
openssl pkcs12 -nocerts -out myapp_key.pem -in myapp.p12
```

7: combine F4 & F5, and u will get F6.pem
```Bash
cat myapp_cert.pem myapp_key.pem > ck_dev.pem
```

8: test connection
```Bash
openssl s_client -connect gateway.sandbox.push.apple.com:2195 -cert myapp_cert.pem -key myapp_key.pem
```

9: the provisioning file,make sure ur provisioning file using the cert u just made.

10: make a distribute version certificate with the same steps (F7.pem, ck.pem). & add it to the provisioning file. if your want to distribute with testflight.

## Coding - iOS



## Coding - Server(PHP)

* developing mode using ssl://gateway.sandbox.push.apple.com:2195 + your ck_dev.pem(F6.pem), 
* when u publish (such as testflight) u need to use ssl://gateway.push.apple.com:2195 + your ck.pem(F7.pem),