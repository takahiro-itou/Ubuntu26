
```
sudo mkdir -p /root/mok
chmod 700 /root/mok
cd /root/mok

sudo openssl req -new -x509 -newkey rsa:2048 \
  -keyout MOK.priv -outform DER -out MOK.der \
  -nodes -days 36500 -subj "/CN=Local Secure Boot Key/"

sudo openssl x509 -inform DER -in MOK.der -outform PEM -out MOK.pem

sudo chmod 600 /root/mok/MOK.priv
```

作成した公開鍵 (.der) を UEFI に登録

```
sudo mokutil --import /root/mok/MOK.der
```
e
