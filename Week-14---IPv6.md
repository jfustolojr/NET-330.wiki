# IPv6
## Why IPv6?
There are a limited number of available IPv4 addresses, so a need for more quickly arose.

There is also a push for more features.

IPv5 was called "ST" and was developed specifically for streaming services.

IP is a bottleneck of protocol suites

![image](https://user-images.githubusercontent.com/59927884/233153141-3b50e6c7-4481-4452-b95d-3d2f97557ac8.png)

## IPv4 vs IPv6
Same:
* Both are connectionless
* IPv6 packets still self-destruct when reaching too many routers on the internet

Different:
* Address size (32-bit to 128-bit)
* Header Format - Almost every field has been changed
  * IPv4 uses include fields to handle any specific field
  * IPv6 uses a standardized field and can use extension headers for optional IP information
    * Always 40 bytes long
    * While longer than IPv4, fewer fields means it is more efficient to process
* Addressing
  * No broadcast addresses/messages (therefore, no ARP)
  * Multicast more common
## IPv6 Format
IPv6 addresses are represented in colon hexadecimal notation. There are groups of 16 bits separated by colons.

Some methods for reducing size are used:
* Removing leading 0s (00f0 becomes f0)
* Zero Compression can be used once to replace multiple fields of zeros with a set of double colons (ffff:0000:0000:ffff becomes ffff::ffff)
  * Only one compression can be used per address. Having multiple makes it impossible to revert back. For example, ffff:0000:0000:0000:ffff:ffff:0000:0000:ffff..... becomes ffff::ffff:ffff::ffff..... Not knowing the original address, and just looking at the double colon notation, it is impossible to determine which gap has 3 sets of 0s, and which has 2.

### Subnetting
![image](https://user-images.githubusercontent.com/59927884/233156594-92e46fce-2dbb-4a86-8cff-eda50c7c8cdc.png)

While not necessary, DHCP servers are used for two reasons: DNS and to keep record of which computers are assigned to an address.