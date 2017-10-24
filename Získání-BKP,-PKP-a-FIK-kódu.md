![Aktualizovat](https://img.shields.io/badge/Stav-aktualizovat-orange.svg?style=plastic)

Od verze 2.0 došlo k velkým změnám v objektu [Dispatcher](https://github.com/filipsedivy/PHP-EET/wiki/Pojmenován%C3%AD-tř%C3%ADd#dispatcher) které vedou ke změnám v možnosti získání povinných kódu.

Původní získání kódu přes metodu `getCheckCodes(Receipt $receipt)` není již doporučeno.

## Získání povinných kódu
Získání povinných kódu se provádí oproti odeslání a ověření [Receiptu](https://github.com/filipsedivy/PHP-EET/wiki/Pojmenován%C3%AD-tř%C3%ADd#receipt) pomocí metody `send(Receipt $receipt)` která je umístěna ve tříde [Dispatcher](https://github.com/filipsedivy/PHP-EET/wiki/Pojmenován%C3%AD-tř%C3%ADd#dispatcher).

V případě chyby, jako je nedostupnost serveru, je vyvolána výjimka `EetException`.

```php
try {

    $dispatcher->send($r);

    // Tržba byla odeslána - můžeme vypsat kód FIK a BKP
    echo sprintf("FIK: %s <br>", $dispatcher->getFik());
    echo sprintf("BKP: %s <br>", $dispatcher->getBkp());

}catch(\FilipSedivy\EET\Exceptions\EetException $ex){

    // Tržba nebyla odeslána - můžeme vypsat kód BKP a PKP
    echo sprintf("BKP: %s <br>", $dispatcher->getBkp());
    echo sprintf("PKP: %s <br>", $dispatcher->getPkp());

}
```