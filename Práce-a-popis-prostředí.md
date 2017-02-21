# Prostřední

## Produkční prostředí tzv. production
Je určeno pro poplatníky EET a bude sloužit pro rutinní provoz, tj. především příjem a potvrzování datových zpráv s údaji o evidovaných tržbách.

## Neprodukční prostředí tzv. playground
Bude sloužit výhradně vývojářům softwaru pro pokladní zařízení, tedy nikoli koncovým uživatelům pokladních zařízení. Zaslání datové zprávy do neprodukčního prostředí není zasláním údajů o evidované tržbě ve smyslu §18 ZoET, tj. FIK vrácený neprodukčním prostředím není platným fiskálním identifikačním kódem.
V neprodukčním prostředí mohou být certifikáty pokladních zařízení vydávány zjednodušeným způsobem.

# Nastavení prostředí
Prostředí se nastavuje pomocí metody který je obsažená ve třídě [Dispatcher](https://github.com/filipsedivy/PHP-EET/wiki/Pojmenován%C3%AD-tř%C3%ADd#dispatcher)

## Nastavení produkčního prostředí
```php
$dispatcher = new Dispatcher($certificate);
$dispatcher->setProductionService();
```

## Nastavení testovacího - neprodukčního prostředí
```php
$dispatcher = new Dispatcher($certificate);
$dispatcher->setPlaygroundService();
```

## Nastavení vlastního prostředí
Pro možnost nastavení vlastního prostředí se používá `setService($service)`.

Tato metoda předpokládá buď cestu k souboru, nebo URL adresu služby.

```php
$dispatcher = new Dispatcher($certificate);
$dispatcher->setService("/Schema/MyService.wsdl");
```

## Prostřední není nastaveno
V případě že prostředí není nastaveno, je vrácena výjímka `ClientException`.

```
ClientException("Not set service");
```