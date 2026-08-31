## 8/24-8/30

while setting up net0 and net1 on fw01 I ran into an issue where I dont have my lan connection available. submitted a ticket with cyber admin waiting for a response currently. got a response and now i have access to the correct lan connection. now ive successfully "cabled" my firewall vm. started up my firewall vm, assigned interfaces on option 1. assigned wan to vtnet0 and lan to vtnet1. I selected option 2 and configured my wan address and set it to my assigned address listed in the class document. setup my lan connection aswell under option 2. now i have switched over to working on my windows machine. i set the networking hardware to be my lan connection i set up on my firewall. started up the windows vm. to send ctrl alt delete you have to open up the sidebar. logged in to windows. set the pc name to be wks01-colton. restarted the computer. setup ipv4 connection on windows aswell. ip set to 10.0.5.100. went through microsoft edge and setup pfsense. unchecked box in wan setup to allow other private networks in through lan. then went back to fw1 and pinged champlain.edu. the result was successfull. went back to windows and run whoami, hostname, ipconfig, and ping -n 1 google.com. then i used the tracert -h 3 champlain.edu to see my hops and make sure my network was set up correct.

## 8/31-9/6

- A Record: used to resolve a name to an IPv4 address

- CNAME: Canonical Name Record, used to alias one name to another

- AAAA: Address Record, used to resolve a name to an IPv6 address

- PTR: Pointer Record, used to resolve IPv4 address to a name (inverse query)

- MX: Mail Exchange, used to identify the email servers for a domain

- SRV: Service Locator, used to locate service such as SIP....

