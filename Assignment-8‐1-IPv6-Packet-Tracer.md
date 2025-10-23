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

<img width="620" height="190" alt="{CBF6E5F9-2E77-4223-8847-6FF0E6E7BD38}" src="https://github.com/user-attachments/assets/525d39f3-d000-4be6-b714-11921c0d1949" />

***

<img width="449" height="153" alt="{A03E2940-09CC-4CBF-B845-B31B08436379}" src="https://github.com/user-attachments/assets/1af5db9a-a433-47cf-8793-75879383933f" />
