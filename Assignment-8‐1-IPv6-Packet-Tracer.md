# IPv6 Configuration on packet tracer.

***

-Each pc should already have a link local address which they can all communicate on through switches 
- However a router needs to be configured in order to communicate across IPv6 

- On the Router go into CLI and in the (Router#) prompt type `enable`, then `config t`, then `ipv6 unicast-routing` now it should look like the following.

<img width="447" height="94" alt="{C73EBB2C-99A5-4D3B-AC46-56FEFE10D76B}" src="https://github.com/user-attachments/assets/e87e519c-3f23-4598-a6fe-bd7dd7d6739b" />

- Then you have to use the command `int g0/0`and set its ipv6 address
- `ipv6 address FE80::1 link` and `ipv6 address FE80::1 link-local` and the command `no shut`
-  This way it will not shut down. 

- Do the same for g0/1
-  `ipv6 address FE80::1 link-local` and the command `no shut`
- We can do the same Ipv6 address because Link local addresses only matter locally
- Now all of them can communicate via the local network 
***

