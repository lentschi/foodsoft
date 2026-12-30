---
title: Bankanbindung
description: Welche österreichischen Banken unterstützt werden und wie ihr sie mit der Foodsoft verknüpft
---

Was die Bankanbindung kann und wie ihr sie einrichtet, steht unter [Bankkonto mit Foodsoft verknüpfen](/de/documentation/admin/finances/bank-accounts). Diese Seite ergänzt, was für Banken in Österreich und den Server der IG FoodCoops gilt.

> Die IG FoodCoops verwendet eine eigene Version des Bankproxy: https://github.com/foodcoopsat/bankproxy
{.is-info}

# Unterstützte Banken

## Vollautomatisch

- Erste Bank: Buchungsimport und Rechnungen bezahlen

> Synchronisation zweimal täglich um ca. 08:00 und 20:00 Uhr (Sommerzeit) bzw. 07:00 und 19:00 Uhr (Winterzeit)
{.is-info}

> Die Bankverbindung muss alle 90 Tage [neu hergestellt werden](/de/documentation/admin/finances/bank-accounts#automatischer-import) (per pushTAN bestätigen).
{.is-warning}

## Halbautomatisch

- Raiffeisen, Umweltcenter Gunskirchen: Buchungsimport und Rechnungen bezahlen
- Holvi
- Oberbank
- Sparda
- Bawag, Easybank

> Auslösen durch ein Mitglied mit Finanzzugriff, siehe [Import](/de/documentation/admin/finances/bank-accounts#import). Zweifaktorauthentifizierung erforderlich.
{.is-info}

Welche Zugangsdaten du beim Importieren eingibst, hängt von der Bank ab, z.B. Disposer-Nr. und PIN. Danach erscheint in deiner Bank-App eine Anfrage für eine Freigabe, z.B. mit einem 4-stelligen Code aus Buchstaben und Zahlen, der auch in der Foodsoft angezeigt wird.

> Falls die Bank deiner Foodcoop hier nicht vorkommt, schreibe bitte im IG-Forum einen Beitrag. Bitte diese Liste ergänzen, falls eine neue Bank hinzugefügt wurde.
{.is-warning}

## Nicht unterstützte Banken

Banken, die von Foodcoops verwendet werden, für die es noch keine Anbindung gibt:
- Bank Austria

## Anbindung für eine neue Bank erstellen

Wie das grundsätzlich geht, steht [in der allgemeinen Anleitung](/de/documentation/admin/finances/bank-accounts#wie-kann-eine-bankanbindung-für-eine-neue-bank-erstellt-werden). Im Forum der IG FoodCoops gibt es dazu:

- [Foodsoft-Bankanbindung für Raiffeisen-Konto](https://forum.foodcoops.at/t/foodsoft-bankanbindung-fuer-raiffeisen-konto/7999/9)Beispiel, wie die Kommunikation von ELBA analysiert wurde
- [Foodsoft mit Bankproxy lokal installieren](https://forum.foodcoops.at/t/foodsoft-mit-bankproxy-lokal-installieren/10542)
{.links-list}

Die Anpassungen für die einzelnen Banken liegen hier: https://github.com/foodcoopsat/bankproxy/tree/main/src/tasks

# Bankkonto einrichten

Folge der [allgemeinen Anleitung](/de/documentation/admin/finances/bank-accounts#bankkonto-einrichten-in-der-foodsoft) mit diesen Angaben:

- **Bankproxy anlegen**: Die Admin-Seite ist https://bankproxy.foodcoops.at/admin. Als *Name* eignet sich z.B. "Foodcoop XY ELBA". Für *Raiffeisen MeinELBA* muss als Typ *at.raiffeisen.elba* ausgewählt werden.
- **Bankgateway anlegen**: Als *URL* wird `https://bankproxy.foodcoops.at` eingetragen, als *Name* z.B. "ELBA". Die *Bedienerlos-Benutzerin* ist nur für die Erste Bank (*ErsteConnect*) nötig, weil derzeit nur dort ein automatischer Import möglich ist.

So sieht die Admin-Seite des Bankproxy aus, nachdem du auf *Create* geklickt hast. Den blau markierten Teil neben *Authorization:* brauchst du für das Bankgateway:

![Admin-Seite des Bankproxy mit den Einstellungen für Raiffeisen](/uploads-austria/admin-finances-bankproxy-admin.png)

## Erste Bank

Falls eure Foodcoop ein Konto bei der Erste Bank hat, gibt es die Möglichkeit, dass die Banktransaktionen von der Foodsoft automatisch im Hintergrund importiert werden. Das manuelle Importieren mit der Freigabe über die s-Identity-App entfällt dadurch.

Für die Verwendung von ErsteConnect ist ein gültiges Zertifikat notwendig, das regelmäßig erneuert werden muss. Die Erste Bank hat dazu eine Kooperation mit I.CA, welche die Zertifikate ausstellt.

Eine detaillierte Anleitung gibt es im Forum: [ErsteConnect-Bankanbindung einrichten](https://forum.foodcoops.at/t/foodsoft-ersteconnect-bankanbindung-einrichten/5965)

# Foodsoft der IG FoodCoops verknüpfen

Ihr könnt eure Foodsoft mit der [Foodsoft der IG FoodCoops](https://app.foodcoops.at/austria) verknüpfen. Dann könnt ihr z.B. eure Überweisungen für Mitgliedsbeitrag und Guthaben mit dem Eingang auf eurem IG-Kontostand verknüpfen, und euer IG-Guthaben scheint im Finanzbericht auf.

> Dafür gibt es im Forum eine genaue Anleitung:
> https://forum.foodcoops.at/t/finanz-anbindung-eure-foodsoft-ig-foodcoops-foodsoft-austria/8009
{.is-success}

Allgemein ist das unter [Andere Foodsoft-Instanz verknüpfen](/de/documentation/admin/finances/bank-accounts#andere-foodsoft-instanz-verknüpfen) beschrieben. Verwendet dabei diese Werte:

| Feld | Wert |
| --- | --- |
| Redirect URI | `https://app.foodcoops.at/`<br>`https://bankproxy.foodcoops.at/callback` |
| Admin-Seite des Bankproxy | `https://bankproxy.foodcoops.at/admin` |
| InstanceURL | `https://app.foodcoops.at/austria` |
| Name des Bankgateways | z.B. IG FoodCoops |
| URL des Bankgateways | `https://bankproxy.foodcoops.at` |
| Name des Bankkontos | z.B. IG FoodCoops Guthaben/Mitgliedsbeitrag |

# Zahlungsreferenz und Erlagschein

[Zahlungsreferenzcodes](/de/documentation/usage/profile-ordergroup#zahlungsreferenz-rechner) könnt ihr nur bei elektronischer Überweisung mit E-Banking zuverlässig verwenden. Bei einem Erlagschein wird der Code sehr wahrscheinlich nicht korrekt eingegeben oder gescannt, und die Foodsoft erkennt ihn dann nicht.
