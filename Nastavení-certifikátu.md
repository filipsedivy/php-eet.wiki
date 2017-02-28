Pro práci s certifikátem se stará třída `Certificate`. Podrobnosti o třídě, je možné se dočíst na stránce [pojmenování tříd](https://github.com/filipsedivy/PHP-EET/wiki/Pojmenován%C3%AD-tř%C3%ADd#certificate).

## Nastavení certifikátu
Pro nastavení certifikátu se používá třída `Certificate` s parametry **cesta** a **heslo**. Certifikát třída přijímá pouze ve formátu **p12**.

```php
$certificate = new Certificate( cesta , heslo );
```

## Testovací certifikát
Z daňové správy pro testování knihovny byl, vystaven certifikát s názvem **EET_CA1_Playground-CZ00000019.p12**. Slouží pro testování funkčnosti a jeho heslo je **eet**.
Pro načtení ze stejné složky jako je umístěn PHP script použijeme následující příkaz.

```php
$certificate = new Certificate(__DIR__."/EET_CA1_Playground-CZ00000019.p12", "eet");
```

Tímto se nám do proměnné `$certificate` uloží privátní a veřejný klíč, které dále přídáme třídě `Dispatcher`.

## Obecně známé problémy
### Usekávání bitů
Při nahrávání certifikátu skrze FTP, některé hostingy usekávájí posledních 20bitů v souboru. V případě že hlásí třída chybný export certifikátu, zkuste porovnat checksum md5 vzdáleného souboru a lokálního souboru.

Vzdálený kontrolní součet, můžete porovnat umístěním a spuštěním následujícího kódu
```php
<?php

$p12File = glob(__DIR__."/*.p12");

foreach($p12File as $file)
{
   echo sprintf("%s - %s", basename($file), md5_file($name));
}
```

Lokální kontrolní součet můžete učinit nahráním souboru na tento web http://onlinemd5.com.

### Oprava
Oprava je bohužel složitější, neboť je nutné vytvářet soubor, který se postará o bezproblémové nahrátí souboru. V případě pomoci, mě neváhejte kontaktovat. Nahrátí certifikátu, v případě že je bit usekáván - tedy kontrolní součet lokální a vzdálený - nesouhlasí, dělám za jednorázovou cenu, 500 Kč.