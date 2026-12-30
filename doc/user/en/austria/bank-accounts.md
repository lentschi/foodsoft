---
title: Bank connection
description: Which Austrian banks are supported and how to link them to Foodsoft
---

What the bank connection can do and how to set it up is described in [Linking a bank account to Foodsoft](/en/documentation/admin/finances/bank-accounts). This page adds what applies to banks in Austria and to the server of IG FoodCoops.

> IG FoodCoops uses its own version of Bankproxy: https://github.com/foodcoopsat/bankproxy
{.is-info}

# Supported banks

## Fully automatic

- Erste Bank: importing transactions and paying invoices

> Synchronisation twice a day at about 08:00 and 20:00 (summer time) or 07:00 and 19:00 (winter time)
{.is-info}

> The connection to the bank has to be [renewed](/en/documentation/admin/finances/bank-accounts#automatic-import) every 90 days (confirm with pushTAN).
{.is-warning}

## Semi-automatic

- Raiffeisen, Umweltcenter Gunskirchen: importing transactions and paying invoices
- Holvi
- Oberbank
- Sparda
- Bawag, Easybank

> Started by a member with access to finances, see [Import](/en/documentation/admin/finances/bank-accounts#import). Two-factor authentication is required.
{.is-info}

Which login details you enter for the import depends on the bank, e.g. disposer number ("Disposer-Nr.") and PIN. Your bank app then asks you for approval, for example with a 4-character code of letters and numbers that Foodsoft displays too.

> If your foodcoop's bank isn't listed here, please write a post in the IG forum. Please add to this list if a new bank has been added.
{.is-warning}

## Unsupported banks

Banks used by foodcoops for which there is no connection yet:
- Bank Austria

## Creating a connection for a new bank

How this generally works is described in the [general instructions](/en/documentation/admin/finances/bank-accounts#how-can-a-connection-for-a-new-bank-be-created). There are posts about it in the forum of IG FoodCoops (in German):

- [Foodsoft bank connection for a Raiffeisen account](https://forum.foodcoops.at/t/foodsoft-bankanbindung-fuer-raiffeisen-konto/7999/9)Example of how the communication of ELBA was analysed
- [Installing Foodsoft with Bankproxy locally](https://forum.foodcoops.at/t/foodsoft-mit-bankproxy-lokal-installieren/10542)
{.links-list}

The adaptations for the individual banks are here: https://github.com/foodcoopsat/bankproxy/tree/main/src/tasks

# Setting up a bank account

Follow the [general instructions](/en/documentation/admin/finances/bank-accounts#setting-up-a-bank-account-in-foodsoft) with these details:

- **Creating a bankproxy**: the admin page is https://bankproxy.foodcoops.at/admin. A suitable *Name* is e.g. "Foodcoop XY ELBA". For *Raiffeisen MeinELBA*, you have to choose the type *at.raiffeisen.elba*.
- **Creating a bank gateway**: enter `https://bankproxy.foodcoops.at` as the *URL* and, for example, "ELBA" as the *Name*. You only need the *User for the automatic import* for Erste Bank (*ErsteConnect*), because an automatic import is currently only possible there.

This is what the admin page of Bankproxy looks like after you click *Create*. You need the part next to *Authorization:*, marked in blue, for the bank gateway:

![Admin page of Bankproxy with the settings for Raiffeisen](/uploads-austria/admin-finances-bankproxy-admin.png)

## Erste Bank

If your foodcoop has an account with Erste Bank, Foodsoft can import the bank transactions automatically in the background. You then no longer have to import them by hand and approve this in the s Identity app.

To use ErsteConnect, you need a valid certificate, which has to be renewed regularly. Erste Bank cooperates with I.CA, which issues the certificates.

There are detailed instructions in the forum (in German): [Setting up the ErsteConnect bank connection](https://forum.foodcoops.at/t/foodsoft-ersteconnect-bankanbindung-einrichten/5965)

# Linking the Foodsoft of IG FoodCoops

You can link your Foodsoft to the [Foodsoft of IG FoodCoops](https://app.foodcoops.at/austria). You can then, for example, link your transfers for membership fees and credit to the incoming payment in your IG account, and your IG credit shows up in the financial report.

> There are detailed instructions for this in the forum (in German):
> https://forum.foodcoops.at/t/finanz-anbindung-eure-foodsoft-ig-foodcoops-foodsoft-austria/8009
{.is-success}

The general procedure is described in [Linking another Foodsoft instance](/en/documentation/admin/finances/bank-accounts#linking-another-foodsoft-instance). Use these values:

| Field | Value |
| --- | --- |
| Redirect URI | `https://app.foodcoops.at/`<br>`https://bankproxy.foodcoops.at/callback` |
| Admin page of Bankproxy | `https://bankproxy.foodcoops.at/admin` |
| InstanceURL | `https://app.foodcoops.at/austria` |
| Name of the bank gateway | e.g. IG FoodCoops |
| URL of the bank gateway | `https://bankproxy.foodcoops.at` |
| Name of the bank account | e.g. IG FoodCoops credit/membership fee |

# Payment references and paper transfer forms

[Payment references](/en/documentation/usage/profile-ordergroup#payment-reference-calculator) only work reliably for electronic transfers with online banking. With a paper transfer form ("Erlagschein"), it is very likely that the code isn't entered or scanned correctly, so that Foodsoft doesn't recognise it.
