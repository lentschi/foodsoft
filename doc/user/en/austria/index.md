---
title: Foodcoops in Austria
description: What is different for foodcoops in Austria than in the rest of this documentation
---

[IG FoodCoops](https://foodcoops.at) supports foodcoops in Austria. Among other things, it runs a server for Foodsoft and a forum.

- [Foodsoft of IG FoodCoops](/en/austria/foodsoft)Address, requesting your own Foodsoft, demo, database and source code
- [Forum and other services](/en/austria/services)Date polls, video conferences, shared texts and spreadsheets, forum
- [Bank connection](/en/austria/bank-accounts)Supported banks and how to set them up
- [VAT](/en/austria/value-added-tax)Which tax rates apply to which goods
- [Deposits](/en/austria/deposits)Returnable containers in Austria
{.links-list}

> Most of the linked pages of IG FoodCoops are only available in German.
{.is-info}

# Addresses

The other pages of this documentation apply to all countries and use example addresses. If your Foodsoft runs on the server of IG FoodCoops, use these instead:

| In the documentation | On the server of IG FoodCoops |
| --- | --- |
| `https://foodsoft.example.org/...` | `https://app.foodcoops.at/...` |
| `https://app.foodcoops.net/<foodcoopname>` | `https://app.foodcoops.at/<foodcoopname>` |
| `noreply@foodsoft.example.org` | `noreply@app.foodcoops.at` |
| `https://bankproxy.example.org` | `https://bankproxy.foodcoops.at` |
| `https://foodsoft.example.org/umbrella` | `https://app.foodcoops.at/austria` |

# Starting a foodcoop

- [Foodcoop founding guide](https://handbuch.foodcoops.at/)Handbook and tips for starting a food cooperative (in German) [PDF download](http://www.bio-austria.at/app/uploads/FoodCoop-Handbuch-Juni-2017.pdf)
{.links-list}

# Contributing

The [guide for the documentation](/en/documentation/development/howtowrite) also applies to the Austrian pages, with these differences:

- Anything that only applies to Austria belongs in this section. The files are in the [repository of the Austrian Foodsoft](https://github.com/foodcoopsat/foodsoft) in the folder `doc/user/en/austria`, the pictures in `doc/user/public/uploads-austria`.
- All other pages come from the international Foodsoft. Only change them [there](https://github.com/foodcoops/foodsoft/tree/master/doc/user), otherwise there will be conflicts with every update.
- Here you may also link to pages of IG FoodCoops that require a login, such as the forum.
