Kompletní popis parametrů nalezete v [popisu rozhraní](http://www.etrzby.cz/assets/cs/prilohy/EET_popis_rozhrani_v3.1.1.pdf). 

| Parametr (XML parametr) | Popis                                                                           | Datová oblast   | Povinný |
|-------------------------|---------------------------------------------------------------------------------|-----------------|---------|
| uuid_zpravy             | UUID zprávy                                                                     | Hlavička        | Ano     |
| dat_odesl               | Datum a čas odeslání zprávy                                                     | Hlavička        | Ano     |
| prvni_zaslani           | První zaslání údajů o tržbě                                                     | Hlavička        | Ano     |
| overeni                 | Příznak ověřovacího módu odesílání                                              | Hlavička        | Ne      |
| dic_pop                 | DIČ poplatníka                                                                  | Data            | Ano     |
| dic_poverujiciho        | DIČ pověřujícího poplatníka                                                     | Data            | Ne      |
| id_provoz               | Označení provozovny                                                             | Data            | Ano     |
| id_pokl                 | Označení pokladního zařízení                                                    | Data            | Ano     |
| porad_cis               | Pořadové číslo účtenky                                                          | Data            | Ano     |
| dat_trzby               | Datum a čas přijetí tržby                                                       | Data            | Ano     |
| celk_trzba              | Celková částka tržby                                                            | Data            | Ano     |
| zakl_nepodl_dph         | Celková částka plnění osvobozených od DPH, ostatních plnění                     | Data            | Ne      |
| zakl_dan1               | Celkový základ daně se základní sazbou DPH                                      | Data            | Ne      |
| dan1                    | Celková DPH se základní sazbou                                                  | Data            | Ne      |
| zakl_dan2               | Celkový základ daně s první sníženou sazbou DPH                                 | Data            | Ne      |
| dan2                    | Celkový základ daně s první sníženou                                            | Data            | Ne      |
| zakl_dan3               | Celkový základ daně s druhou sníženou sazbou DPH                                | Data            | Ne      |
| dan3                    | Celkový základ daně s druhou sníženou                                           | Data            | Ne      |
| cest_sluz               | Celková částka v režimu DPH pro cestovní službu                                 | Data            | Ne      |
| pouzit_zboz1            | Celková částka v režimu DPH pro prodej použitého zboží se základní sazbou       | Data            | Ne      |
| pouzit_zboz2            | Celková částka v režimu DPH pro prodej použitého zboží s první sníženou sazbou  | Data            | Ne      |
| pouzit_zboz3            | Celková částka v režimu DPH pro prodej použitého zboží s druhou sníženou sazbou | Data            | Ne      |
| urceno_cerp_zuct        | Celková částka plateb určená k následnému čerpání nebo zúčtování                | Data            | Ne      |
| cerp_zuct               | Celková částka plateb, které jsou následným čerpáním nebo zúčtováním platby     | Data            | Ne      |
| rezim                   | Režim tržby                                                                     | Data            | Ano     |
| pkp                     | Podpisový kód poplatníka (PKP)                                                  | Kontrolní koódy | Ano     |
| bkp                     | Bezpečnostní kód poplatníka (BKP)                                               | Kontrolní kódy  | Ano 