![Aktualizovat](https://img.shields.io/badge/verze%20PHP%20EET->=v3.0.1-green.svg?style=plastic)

Při opakovaném posílání používáme zcela identický [`Receipt`](https://github.com/filipsedivy/PHP-EET/blob/master/src/Receipt.php) z původního požadavku.

```php
/** @var Dispatcher $dispatcher */
$dispatcher = GetDispatcher(); // <-- Získání dispatcheru

/** @var Receipt $receipt */ 
$receipt = GetLastReceipt(); // <-- Získání původního Receiptu 
$bkp = GetLastBkp(); // <-- Získání BKP kódu z neodeslaného requestu
$pkp = GetLastPkp(); // <-- Získání PKP kódu z neodeslaného request

$uuid = UUID::v4(); // <-- UUID se generuje úplně nové!

$receipt->uuid_zpravy = $uuid; // <-- Přepíšeme původní UUID za nové
$receipt->bkp = $bkp; // <-- Předáme původní BKP kód
$receipt->pkp = $pkp; // <-- Je třeba jej předat v binární podobě, v případě base64 neprojde zpráva kontrolou!
$receipt->prvni_zaslani = false; // <-- Nejedná se o první zaslání, a proto nastavíme příznak prvního zaslání na (bool) false

// Odesílání již probíhá zcela stejně, jako u jiných zpráv
$dispatcher->send($receipt);

```
- Všechny `Get...()` funkce jsou pouze **ilustrativní** a v této třídě neexistují.
- Ukázka kódu https://github.com/filipsedivy/PHP-EET/blob/master/examples/repeat_send.php

# Zdroj

[etrzby.cz - Příklad datové zprávy II.](http://www.etrzby.cz/assets/cs/prilohy/Priklady_datove_zpravy_II.pdf) - 14. Opakované zaslání tržby

![Etržby.cz](https://i.imgur.com/ihzEg0g.png)