.. _tutorial_neaktivni:

=============================================
Aktivace konfigurace AIS přenesené z JIP/KAAS
=============================================

Přiřazení správce konfigurace
=============================

Pro zaktivnění neaktivního AIS jsou potřeba tyto údaje:

    - název a unikátní kód (zkratka)
    - subjekt správce
    - návratová URL 
    - autentizační certifikát
    
V našem příkladu zaktivníme neaktivní konfiguraci AIS pro schvalování formulářů spravovanou Ministerstvem administrativních záležitostí, jehož lokální administrátorem je Humphrey Appleby.

Základní údaje
--------------

Na záložce AIS vybereme ve filtru neaktivní AIS. Vyplníme/upravíme základní údaje.

**Zkratka** je jedinečný kód (identifikátor) AIS v CAAIS. Důrazně doporučujeme volit pouze *bezpečné ASCII znaky* bez mezery a jiných bílých znaků.

Jako **povolenou doménu** zvolíme *gov.cz*.

Návratovou URL po autentizaci necháme prázdnou – slouží pouze pro AIS využívající legacy protokol JIP/KAAS. **Návratovou URL po autentizaci** vyplníme dle vlastní aplikace – na tuto adresu je uživatel po autentizaci přesměrován spolu s tokenem (*sessionId*) přihlášení.

Správce konfigurace AIS
-----------------------

V dalším kroku přiřadíme AIS **správce**. Může jím být jakýkoli uživatel provozovatele. Pro jednoduchost volíme sami sebe. Po založení má správce pravomoc dokončit nastavení AIS.

.. figure:: images/fig04.webp
   :width: 1000px
