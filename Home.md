# Open Source Point of Sale

[Demo](https://demo.opensourcepos.org/) | [Installation](https://github.com/opensourcepos/opensourcepos/blob/master/docs/INSTALL.md) | [Usage Guide](Getting-Started-usage)

---

A **web-based Point of Sale (POS) application** for managing stock and tracking sales. Features receipt printing, quotations, and invoicing.

## Key Features

| Category | Features |
|----------|----------|
| **Sales** | Point of Sale register, Sales/Returns with transaction logging, Receipt printing |
| **Inventory** | Stock management, Items and Kits, Barcode generation, Stocktake |
| **Customers** | CRM, Customer/Supplier database, Gift cards, Rewards |
| **Restaurant** | Table management, Kitchen printing |
| **Financials** | Expenses tracking, Cash up function, Multi-currency support |
| **Reporting** | Sales reports, Inventory status, Custom reports |

See the [Complete Feature Datasheet](Complete-feature-datasheet) for more information.

## Documentation Overview

### User Documentation

| Topic | Description |
|-------|-------------|
| [Installation (repo)](https://github.com/opensourcepos/opensourcepos/blob/master/docs/INSTALL.md) | Install on your server (official docs) |
| [Upgrading (repo)](https://github.com/opensourcepos/opensourcepos/blob/master/docs/UPGRADE.md) | Upgrade an existing installation |
| [Getting Started - Usage](Getting-Started-usage) | Learn how to use the application |
| [Hardware Support](Supported-hardware-datasheet) | Supported printers, scanners, etc. |
| [Printing Configuration](Printing) | Configure receipt printers |
| [Weighted Barcodes](Weighted-Barcodes) | Configure scale barcodes |

### Developer Documentation

| Topic | Description |
|-------|-------------|
| [Development Index](Development-Index) | Technical documentation index |
| [Development Environment](Development-Environment) | Set up development environment |
| [Error Logging](Error-Logging) | Debug and logging |
| [Adding Translations](Adding-translations) | Help translate |
| [Localisation Support](Localisation-support) | Language configuration |

### Installation Guides

Installation and server requirements now live in the repository (the source of
truth, kept up to date with each release):

| Guide | Location |
|-------|----------|
| [INSTALL.md](https://github.com/opensourcepos/opensourcepos/blob/master/docs/INSTALL.md) | Requirements, local, Docker, Nginx+Docker, cloud (official) |
| [Community guides](https://github.com/opensourcepos/opensourcepos/tree/master/docs/install) | Raspberry Pi, Nginx/LEMP, XAMPP, IIS |
| [BUILD.md](https://github.com/opensourcepos/opensourcepos/blob/master/docs/BUILD.md) | Build from source |
| [UPGRADE.md](https://github.com/opensourcepos/opensourcepos/blob/master/docs/UPGRADE.md) | Upgrading (incl. MySQL 8.x) |

## Support

- **Create a ticket:** [GitHub Issues](https://github.com/opensourcepos/opensourcepos/issues/new)
- **Chat:** [Gitter](https://app.gitter.im/#/room/#opensourcepos_Lobby:gitter.im)
- **Wiki:** You're reading it!

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **PHP** | 8.2 | 8.3 - 8.4 |
| **MySQL/MariaDB** | 5.7 / 10.x | 8.0+ / 10.6+ |
| **Apache** | 2.4 | 2.4.64+ |
| **Browser** | Firefox 34+, Chrome 40+ | Modern browser |

⚠️ **PHP ≤ 8.1 is NOT supported**

See the [Server Requirements section of INSTALL.md](https://github.com/opensourcepos/opensourcepos/blob/master/docs/INSTALL.md#server-requirements) for full details.

## License

Open Source Point of Sale is licensed under MIT terms. The footer signature must be retained in every page.

See [LICENSE](https://github.com/opensourcepos/opensourcepos/blob/master/LICENSE) for details.

---

## Donate

If you like this project and are making money out of it, consider [buying us a coffee](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MUN6AEG7NY6H8) to help keep development going.

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MUN6AEG7NY6H8)