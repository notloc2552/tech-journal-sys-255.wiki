all commands used for file permission assignment.

```bash
useradd Alice
useradd Bob
useradd Charlie

groupadd Marketing
groupadd Management

usermod -aG Marketing Bob
usermod -aG Marketing Charlie
usermod -aG Management Alice

mkdir /marketing
mkdir /management

touch /marketing/newproducts.txt
echo "New products coming soon" > /marketing/newproducts.txt
chown Bob:Marketing /marketing/newproducts.txt
chmod 640 /marketing/newproducts.txt
chown root:Marketing /marketing
chmod 750 /marketing

touch /management/bobreview.txt
echo "Bob's annual review" > /management/bobreview.txt
chown Alice:Management /management/bobreview.txt
chmod 640 /management/bobreview.txt
chown root:Management /management
chmod 750 /management
```