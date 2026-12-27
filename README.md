# Billing Core

> **Superseded by [module-module-billing-billing-core](https://github.com/liberusoftware/module-module-billing-billing-core).** This repository declares the same package name, but Packagist does not read it for that package. Packagist does still serve the older `liberusoftware/billing-billing-core` (0.1.3) from this repository; it also creates a `billing_accounts` table, so do not install it alongside the live package. Liberu Billing maintains this package in its `modules/module-billing-billing-core` folder and publishes it to [module-module-billing-billing-core](https://github.com/liberusoftware/module-module-billing-billing-core), which Packagist reads for `liberusoftware/module-billing-billing-core` (0.1.6 as of 27 December 2026). Make changes in Liberu Billing, not here.

Framework-neutral primitives shared by Liberu billing capabilities.

The billing core owns tenant-scoped accounts, contacts, currencies, tax
profiles, numbering sequences, payment terms, and billing settings. Domain
actions and policies are exposed through the core API, Filament resources, and
Livewire components.

This package provides deterministic minor-unit amounts and inclusive billing
periods. It deliberately has no dependency on the application `App\\` namespace,
so catalog, invoicing, payments, and presentation modules can depend on the
same core contract without coupling to one another.
