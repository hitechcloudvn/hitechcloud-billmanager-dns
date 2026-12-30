<p align="center"><img src="images/banner-en.png" alt="HiTechCloud DNS Hosting for BILLmanager"></p>

# HiTechCloud DNS Hosting for BILLmanager: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

BILLmanager 6 processing module that orders HiTechCloud DNS Hosting for your tariffs.

Download: [PowerPoint](hitechcloud-billmanager-dns-en.pptx) · [PDF](hitechcloud-billmanager-dns-en.pdf)

## Managed DNS as a product you can invoice

| Before | With this project |
| --- | --- |
| DNS plans are activated by hand after each payment | open places the order and pays it from your credit |
| A failed payment can turn into a second order | A retry only settles the open invoice, it never orders twice |
| Failed operations are found only when a customer complains | Errors are stored on the operation; after 10 attempts a task is opened |

## What the processing module does

<img src="images/features-en.png" alt="Order and payment; Tariff mapping; Renewal once per period; Status sync; Explicit suspension; Errors become tasks">

## From paid invoice to a working DNS service

<img src="images/flow-en.png" alt="Order paid → Tariff resolved → Ordered and paid → DNS ready">

## What install.sh copies

| Part | What it does |
| --- | --- |
| processing/pmhitechclouddns | Executable that BILLmanager starts for each command |
| etc/xml/ | billmgr_mod_pmhitechclouddns.xml: module description, settings form, tariff form |
| lib/ + vendor/ | hitechcloud-billmanager-core and the HiTechCloud PHP SDK |
| install.sh, uninstall.sh | Copy into /usr/local/mgr5 and clear the XML cache, or remove |
| Product type | hitechclouddns (recommended), or the standard type dnshost |

## Install on BILLmanager 6

1. Check SHA256SUMS, unzip and run install.sh as root
2. Add the product type hitechclouddns
3. Add the processing module, choose OTE and check the connection
4. Create tariffs and link each one to a HiTechCloud product

```bash
unzip hitechcloud-billmanager-dns-vX.Y.Z.zip
sh hitechcloud-billmanager-dns/install.sh

# list products, cycles and marked-up prices
export HITECHCLOUD_TOKEN=hbuat_...
cd /usr/local/mgr5/lib/hitechcloud-billmanager-dns
vendor/bin/hitechcloud-billmanager-catalog \
  dns --markup=1.2 --rounding=1000
```

## Check these before you sell

- **Not run on a real BILLmanager yet.** Checked with a BILLmanager simulation and the OTE sandbox. Test on your own installation with OTE first
- **Requirements.** BILLmanager 6, php-cli 8.1+ with pdo_mysql, simplexml, dom and proc_open, HiTechCloud token and credit
- **Not implemented.** Tariff import, statistics, password change and control panel login; add-on changes are not forwarded
- **No suspend in the API.** The HiTechCloud service keeps running and stays billed to you, even when BILLmanager shows it as suspended

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-billmanager-dns-en.pdf)
