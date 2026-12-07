# sanctionsEvaders
This repository stores IPs and other information about Iran's nation-owned centralised IP Transit ASN49666 Telecommunications Infrastructure Company (TIC) used to SNAT / load balance dst IPs to avoid sanctions either by company or CDN providers.

## What this means?
When you access websites over SNATed IPs, your local IP doesn't matter whether you're using NAT or you requested public IP, as long as it passes TIC's core router at Internet edges, without configuring exclusion rules on their router, your src IP accessing affected services will be NAT again with their shared IP pool, the pool is generally shared by the entire Iran population, some report claims in certain area mobile carriers apply additional SNAT but it's downstream behaviour, in this repo, the records are about their upstream behaviour which is TIC, and it's nation-wide, 99.99% IPs are affected by this sanction evade service. To help people understand, basically TIC gave the entire Iran's population a free VPN.

## Example of list of affected services

|Name| Type |
|--|--|
| Dell.com | Computers or servers after-sale services |
| Lenovo.com | Computers or servers after-sale services |
| ChatGPT.com | U.S. AI |
| Claude.AI | U.S. AI |
| Google Cloud Platform | CDN |
| Akamai | CDN |

## Naming scheme

|File name | Description |
|--------------------------------------------------------------------------------------------------------|--|
| [snated_ips.txt](https://github.com/BGPLover/sanctionsEvaders/blob/main/snated_ips.txt "snated_ips.txt")                                                                                                       | List of dst IPs that are being affected by nation-wide SNAT |
| [outbound_ips.txt](https://github.com/BGPLover/sanctionsEvaders/blob/main/outbound_ips.txt) | List of src IPs that are being used to access SNATed IPs |
| [cf_snated_ips.txt](https://github.com/BGPLover/sanctionsEvaders/blob/main/cf_snated_ips.txt) | List of affected Cloudflare dst IPs |
