==============================
Technická specifikace SAML 2.0
==============================

*Tato kapitola obsahuje podrobnou technickou specifikaci pro komunikaci systémů AIS se systémem CAAIS pomocí protokolu SAML 2.0.*

.. _api_saml:autokonfigurace:

SAML 2.0 autokonfigurace
========================


Na následující URL adrese je k dispozici XML s metadaty služby:

.. list-table::
   :name: api_saml:metadata_url
   :header-rows: 1

   * - Prostředí
     - Adresa
   * - testovací
     - https://rest-externalsaml2api.caais-test-ext.gov.cz/samlIdpMetadata.xml
   * - provozní
     - https://rest-externalsaml2api.caais.gov.cz/samlIdpMetadata.xml

Pokud jste připojeni do Centrálního místa služeb (CMS), použijete místo domény **gov.cz** doménu **cms2.cz**.

V autokonfiguračním souboru s metadaty jsou obsaženy informace o endpointech a vazbách (*bindings*), o podepisovacím  certifikátu IdP a dále seznam atributů uživatele, které se vrací v odpovědi webové služby.


.. list-table:: Popis jednotlivých atributů a elementů v XML souboru s metadaty
   :name: api_saml:metadata
   :header-rows: 1

   * - Atribut
     - Popis
   * - ``Signature``
     - Podpis XML souboru a certifikát pro ověření platnosti tohoto podpisu dle XML‑DSig.
   * - ``KeyDescriptor use="signing"``
     - Podepisovací certifikát webové služby zakódovaný v *Base64*.
   * - ``SingleSignOnService``
     - Endpoint pro přihlášení. Je podporována vazba *HTTP-Redirect binding* a *HTTP-POST binding*.
   * - ``SingleLogoutService``
     - Endpoint pro odhlášení. Je podporována vazba *HTTP-Redirect binding* a *HTTP-POST binding*.
   * - ``Attribute``
     - Element obsahující informace o atributu uživatele, který se vrací v *Response*. Ve výchozím nastavení vrací systém CAAIS pouze takovou sadu atributů, o které je explicitně požádán v *AuthnRequestu* – automaticky se tedy nevrací kompletní seznam atributů; toto chování lze nicméně :ref:`změnit v konfiguraci AIS<api_saml:attrs_aliasing>`.


.. _api_saml:autokonfigurace_ais:

Metadata dle konfigurace AIS
----------------------------

Pokud již máte v CAAIS založenou konfiguraci AIS, je vhodnější použít specifickou URL s metadaty, která zohledňují obsah konfigurace a její odlišnosti od výchozích hodnot.

.. list-table::
   :name: api_saml:ais_metadata_url
   :header-rows: 1

   * - Prostředí
     - Adresa
   * - testovací
     - https://rest-externalsaml2api.caais-test-ext.gov.cz/samlIdpMetadata.xml?aisId=CAAIS_GUI
   * - provozní
     - https://rest-externalsaml2api.caais.gov.cz/samlIdpMetadata.xml?aisId=CAAIS_GUI

Pokud jste připojeni do Centrálního místa služeb (CMS), použijete místo domény **gov.cz** doménu **cms2.cz**.
``CAAIS_GUI`` nahradíte identifikátorem (zkratkou) své konfigurace AIS v CAAIS.

V metadatech se zobrazují pouze ty atributy, které nemají nastaveno automatické odesílání v konfiguraci AIS v CAAIS; zobrazují se tedy jen ty atributy, o jejichž zaslání je nutné explicitně žádat v *AuthnRequest*.


.. _api_saml:bindigs:

Zasílání SAML požadavků
=======================

CAAIS podporuje dva způsoby `zaslání požadavku (bindings) <saml_doc-bindings_>`_: *HTTP-Redirect binding* a *HTTP-POST binding*. Tyto způsoby se liší metodou odeslání dat, kódováním SAML požadavku a připojením podpisu, jak je uvedeno v tabulce níže. Vlastní SAML požadavek se předává *zakódovaný* v atributu ``SAMLRequest``, odpověď na něj pak v atributu ``SAMLResponse``. Je-li potřeba na straně AIS odlišit více odeslaných požadavků, lze využít ještě nepovinný parametr ``RelayState`` o délce nejvýše 80 znaků pro uložení vlastního identifikátoru požadavku; v odpovědi ze systému CAAIS se pak tento identifikátor vrací.

.. list-table:: Porovnání *HTTP-Redirect binding* a *HTTP-POST binding*
   :name: api_saml:bindings
   :header-rows: 1
   :widths: 3 10 10

   * -
     - *HTTP-Redirect binding*
     - *HTTP-POST binding*
   * - Identifikátor
     - ``urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect``
     - ``urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST``
   * - Transport
     - HTTP GET
     - HTTP POST (HTML ``<form>``)
   * - Parametry Request
     - SAMLRequest, RelayState (volitelný), SigAlg, Signature
     - SAMLRequest, RelayState (volitelný)
   * - Parametry Response
     - SAMLResponse, RelayState (volitelný), SigAlg, Signature
     - SAMLResponse, RelayState (volitelný)
   * - Proces kódování
     - 1. XML serializace
       2. raw DEFLATE komprese (:rfc:`1951`)
       3. Base64 kódování (:rfc:`4648`)
       4. URL kodování (:rfc:`3986#section-2.1`)
     - 1. XML serializace
       2. Base64 kódování (:rfc:`4648`)
   * - Podpis
     - Query‑param signature (parametry SigAlg, Signature)
     - `Enveloped XML-DSig <xml_doc-xmldsig_>`_ (uvnitř XML)
   * - Typické použití
     - AuthnRequest, LogoutRequest, LogoutResponse
     - AuthnRequest, LogoutRequest, Response, LogoutResponse
   * - Poznámka
     - limit délky URL (~2–4 kB), nutnost přesného řazení parametrů při podpisu
     - nejběžnější binding

Limit na délku URL, kterou je ještě schopen zpracovat webový server, představuje hlavní omezení pro *HTTP-Redirect binding*, které jej vylučuje z praktického použití pro *Response*; pro *LogoutResponse* nicméně použitelný je.

Binding u *Response* nemusí být stejný jako binding u jejího *AuthnRequest*, ale lze jej řídit atributem ``ProtocolBinding`` v ``AuthnRequest``. Binding u *LogoutResponse* vždy odpovídá použitému binding u jejího *LogoutRequest*.

CAAIS vyžaduje, aby všechny SAML požadavky AIS byly podepsané pomocí certifikátu, který je uveden v konfiguraci AIS v CAAIS. CAAIS pak vrací odpovědi podepsané svým certifikátem zveřejněným v metadatech.


.. _api_saml:bindigs:redirect:

HTTP-Redirect Binding
---------------------

Autentizační požadavek se zasílá na endpoint HTTP metodou GET.

Vlastní SAML požadavek je před vložením do parametru URL ``SAMLRequest`` zakódován:  XML požadavku je nejprve zkomprimováno [#]_ metodou *Raw DEFLATE* (:rfc:`1951`), následně je kódováno do *Base64* (:rfc:`4648`) a nakonec je ještě *URL enkódováno* (:rfc:`3986#section-2.1`).

.. [#] s cílem zmenšit velikost dat, aby je bylo možné vložit do URL, jejíž délka je omezená

Po sestavení *query string* v podobě a pořadí ``SAMLRequest=<encoded…>&RelayState=<encoded…>&SigAlg=<encoded…>`` (hodnoty všech parametrů jsou *URL encoded*) je vypočten zvoleným algoritmem heš pro *query string* a vytvořen podpis. Binární hodnota podpisu se kóduje nejprve do *Base64* a následně se *URL enkóduje*, aby se mohla přidat do *query string* jako poslední parametr ``Signature``. Podpis musí být vytvořen na základě certifikátu registrovaném pro AIS v CAAIS.


.. list-table:: Běžné algoritmy podpisu
   :name: api_saml:signing_algos
   :header-rows: 1

   * - Algoritmus
   * - `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`
   * - `http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256`



.. admonition:: Příklad URL se SAML Request připravené pro odeslání jako GET požadavek
   :class: note

   .. code::

      https://rest-externalsaml2api.caais-test-ext.gov.cz/samlAuthnRequest?
      SAMLRequest=PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNv…
      &RelayState=SomeOpaqueToken
      &SigAlg=http%3A%2F%2Fwww.w3.org%2F2001%2F04%2Fxmldsig-more%23rsa-sha256
      &Signature=YWFhQmJiQ2NjRG…

Odpověď je předávána analogicky, jen místo atributu ``SAMLRequest`` je použit atribut ``SAMLResponse``.


.. _api_saml:bindigs:post:

HTTP-POST Binding
-----------------

Autentizační požadavek se zasílá na endpoint HTTP metodou POST. Na straně webového klienta je tak nutné (auto)odeslat HTML formulář uvedený níže.

.. admonition:: Příklad HTML formulář se SAML Request pro odeslání metodou POST
   :class: note

   .. code:: xml

      <form action="https://rest-externalsaml2api.caais-test-ext.gov.cz/samlAuthnRequest" method="post">
          <input type="hidden" name="SAMLRequest"
                 value="PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0i…"/>
          <input type="hidden" name="RelayState"
                 value="SomeopaqueToken"/>
          <noscript><input type="submit" /></noscript>
      </form>

XML požadavku je před vložením do parametru ``SAMLRequest`` nejprve podepsáno jako *Enveloped XML-DSig* a následně kódováno do *Base64* (není však ani komprimováno, ani *url enkódováno*). Podpis musí být vytvořen na základě certifikátu registrovaném pro AIS v CAAIS.

Odpověď je předávána analogicky, jen místo atributu ``SAMLRequest`` je použit atribut ``SAMLResponse``.

.. admonition:: Povinné vložení podpisového certifikátu
   :class: warning

   CAAIS – v odchylce od specifikace *XML-DSig* – stanovuje povinnost zahrnout do podpisu také embedded X.509 certifikát. Element ``Signature`` proto musí obsahovat element ``KeyInfo``, v němž je uveden element ``X509Data`` obsahující *Base64*‑kódovaný certifikát odpovídající použitému podpisovému klíči.


.. _api_saml:login_url:

Odeslání AuthnRequest
=====================

Pokud systém AIS zjistí, že uživatel přistupující na stránku AIS není přihlášen, vygeneruje SAML *AuthnRequest* a přesměruje uživatelův webový prohlížeč s tímto požadavkem pomocí zvoleného *binding* na endpoint CAAIS uvedený v autokonfiguraci, kde se uživatel přihlásí.

.. list-table::
   :name: api_saml:authn_endpoints
   :header-rows: 1

   * - Prostředí
     - Adresa
   * - testovací
     - https://rest-externalsaml2api.caais-test-ext.gov.cz/samlAuthnRequest
   * - provozní
     - https://rest-externalsaml2api.caais.gov.cz/samlAuthnRequest

Pokud jste připojeni do Centrálního místa služeb (CMS), použijete místo domény **gov.cz** doménu **cms2.cz**.


.. _api_saml:request:

Definice AuthnRequest
---------------------

Níže je uvedena definice XML struktury pro nezakódovaný SAML request typu SAML 2.0 AuthnRequest:

.. list-table:: Popis jednotlivých atributů a elementů v SAML 2.0 AuthnRequest
   :name: api_saml:authnrequest
   :header-rows: 1

   * - Atribut
     - Popis
   * - ``AuthnRequest``
     - Element obsahující vlastní atributy SAML requestu.
   * - ``AssertionConsumerServiceURL``
     - Obsahuje URL pro odpověď; URL musí být povolená (white list) v konfiguraci AIS v CAAIS.
   * - ``Destination``
     - :ref:`URL endpointu CAAIS pro přihlášení<api_saml:login_url>`; z hodnoty atributu lze ověřit, že request je určen pro CAAIS.
   * - ``ID``
     - Jedinečné ID SAML requestu, který si definuje AIS. CAAIS v SAML response vrací stejnou hodnotu v atributu ``InResponseTo``.
   * - ``IssueInstant``
     - Datum a čas vygenerování SAML requestu.
       CAAIS z důvodu bezpečnosti ve chvíli zpracování ignoruje SAML requesty starší než 60 minut.
   * - ``ProtocolBinding``
     - Určuje, který binding má být použit pro zaslání odpovědi Response. (nepovinné)
   * - ``Issuer``
     - Zkratka AIS uvedená v CAAIS.
   * - ``Signature``
     - Při HTTP-POST Binding: Podpis XML souboru dle XML‑DSig. Je nutné použít certifikát registrovaný u AIS v CAAIS.
   * - ``Extensions``
     - Rozšíření požadavku.
   * - ``SPType``
     - Typ Service Providera dle eIDAS (veřejný, privátní). V systému CAAIS se aktuálně hodnota tohoto atributu ignoruje.
   * - ``RequestedAttributes``
     - Seznam povinných/nepovinných :ref:`údajů (atributů) uživatele<api_saml:response_attrs>`, které AIS požaduje vrátit z CAAIS.
   * - ``AuthnContextClassRef``
     -  Požadovaná :ref:`úroveň záruky ověření (LoA) <api_saml:loa>`.


.. admonition:: Příklad SAML Request (XML před zakódováním)
   :class: note

   .. literalinclude:: _static/xml/saml-authnrequest.xml
      :language: xml

   Uživatel se přihlašuje do AIS se zkratkou *Example_AIS*. Jedná se pravděpodobně o vývojáře, neboť návratová adresa, kam se bude předávat SAML response, míří na *localhost*. Ke standardní identifikaci uživatele pomocí ``NameID`` jsou navíc požadovány jen dva atributy a to uživatelské jméno a e-mail. Autentizace uživatele musí mít úroveň záruky ověření alespoň *značná*.


.. _api_saml:response_url:

Příjem Response
===============

Systém CAAIS posílá SAML odpověď zpět AIS pomocí požadovaného *binding* – prakticky vždy *HTTP-POST* – na endpoint určený v atributu ``AssertionConsumerServiceURL`` v požadavku ``AuthnRequest``. Adresa endpointu přitom musí být uvedena mezi povolenými v konfiguraci AIS v CAAIS, jinak CAAIS požadavek o autentizaci odmítne.

Vlastní odpověď je předána v parametru ``SAMLResponse``. Hodnota je zakódovaná postupem předepsaným pro použitý *binding*, dekódovat ji je nutné opačným postupem. Pokud byl v požadavku použit parametr ``RelayState``, je vrácen se stejnou hodnotou.

.. admonition:: Příklad HTML formuláře se SAML response pro odeslání metodou POST
   :class: note

   .. code:: xml

      <form action="https://myais.example.com/saml-login" method="post">
          <input type="hidden" name="SAMLResponse"
                 value="PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0i…"/>
          <input type="hidden" name="RelayState"
                 value="SomeopaqueToken"/>
          <noscript><input type="submit" /></noscript>
      </form>


.. _api_saml:response:

Definice Response
-----------------

Níže je uvedena definice XML struktury *Response* po dekódování, kdy je část *Assertion* zatím přítomna ve formě zašifrovaného ``EncryptedAssertion``. Nešifrovanou část *Response* lze chápat jako transportní obálku, která zajišťuje integritu a autenticitu doručení zprávy (podpis *Response*) a poskytuje metadata o transakci — například časové údaje, identifikaci IdP a AIS či stav odpovědi.

Údaje o autentizovaném uživateli a jeho atributy jsou obvykle obsaženy až uvnitř ``Assertion``. Šifrování *Assertion* zajišťuje, že citlivé informace nejsou čitelné pro žádnou entitu kromě cílového AIS.

.. list-table:: Popis jednotlivých atributů a elementů Response
   :name: api_saml:response-encrypted
   :header-rows: 1

   * - Atribut
     - Popis
   * - ``Response``
     - Element obsahující vlastní atributy SAML requestu.
   * - ``Issuer``
     - Identifikátor CAAIS ve funkci Identity Provider.
   * - ``Signature``
     - Při HTTP-POST Binding: Podpis XML souboru a certifikát pro ověření platnosti tohoto podpisu.
   * - ``Status`` ``StatusCode``
     - Indikace úspěchu či neúspěchu autentizace.
   * - ``EncryptedAssertion``
     - Zašifrované informace o uživateli standardem XML‑Enc. Klíč ``EncryptedKey`` šifry AES byl zašifrován pomocí certifikátu registrovaném u AIS v CAAIS.

.. admonition:: Příklad Response se zašifrovaným *Asssertion*
   :class: note

   .. literalinclude:: _static/xml/saml-response-encrypted.xml
      :language: xml

Po dešifrování se element ``EncryptedAssertion`` podle pravidel XML‑Enc nahradí nešifrovaným elementem ``Assertion``. Jak je vidět z příkladu níže, element ``Assertion`` je samostatně podepsán a opakuje některé údaje z nešifrované části Response (např. ``Issuer``, časové značky nebo ``SubjectConfirmationData``). To umožňuje předat a zpracovat *Assertion* samostatně, nezávisle na okolní Response, včetně ověření původu a neměnnosti uživatelských dat.


.. list-table:: Popis jednotlivých atributů a elementů v části ``Assertion``

   * - ``Subject``
     - Základní informace autentizovaného uživatele, např. pseudonym (hlavní identifikátor) ``NameID``.
   * - ``SubjectConfirmation``
     - Údaje pro validaci samotného subjektu: atributy ``Recipient``, ``InResponseTo``, ``NotOnOrAfter``
   * - ``Conditions``
     - Politika platnosti *assertions*: ``AudienceRestriction``, ``NotBefore``, ``NotOnOrAfter``
   * - ``AttributeStatement``
     - Element se seznamem atributů autentizovaného uživatele (identity), viz tabulka kapitola :ref:`api_saml:response_attrs`.
   * - ``AuthnContextClassRef``
     - Skutečně dosažené LoA (detail viz kapitola :ref:`api_saml:loa`).


.. admonition:: Příklad dešifrovaného *Assertion* v Response
   :class: note

   .. literalinclude:: _static/xml/saml-assertion.xml
      :language: xml


.. _api_saml:nameid:

NameId
------

Pro jednoznačnou identifikaci přihlašovaného uživatele obsahuje element ``NameId`` BSI (UUID) profilu uživatele. Toto chování odpovídá výchozímu nastavení formátu ``NameId`` :abbr:`persistent (urn:oasis:names:tc:SAML:2.0:nameid-format:persistent)`.

Kvůli kompatibilitě jest lze v konfiguraci jednotlivého AIS změnit formát pro ``NameId`` na :abbr:`email (urn:oasis:names:tc:SAML:2.0:nameid-format:email)` – pak ``NameId`` obsahuje pseudo e-mailovou adresu ve tvaru *BSI␣profilu␣uživatele@profile.caais.gov.cz*. Změna nastavení se promítne do :ref:`api_saml:autokonfigurace_ais`.

Konkrétní formát hodnoty ``NameId`` je možné vyžádat i explicitně atributem ``<NameIDPolicy>`` v *AuthnRequest*. Takto vyžádaný formát má přednost před nastavením v konfiguraci AIS v CAAIS a ``<NameId>`` se vrací v *Response* ve vyžádaném formátu.

.. list-table:: Podporované NameIDPolicy
   :name: api_saml:nameid_format
   :header-rows: 1

   * - Formát
     - Identifikátor
   * - persistent
     - `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent`
   * - email
     - `urn:oasis:names:tc:SAML:2.0:nameid-format:email`


.. _api_saml:response_attrs:

Seznam atributů uživatele (identity)
====================================

CAAIS může vracet v SAML response následující údaje o autentizovaném uživateli.


.. list-table:: Seznam atributů uživatele
   :header-rows: 1
   :name: api_saml:response_attrs_table

   * - Atribut
     - Identifikátor atributu
     - Atribut z datového modelu
   * - Příjmení
     - \http://eidas.europa.eu/attributes/naturalperson/CurrentFamilyName
     - "Profil"."Fyzická osoba"."příjmení" (Profile.PhysicalPerson.lastName)
   * - Jméno
     - \http://eidas.europa.eu/attributes/naturalperson/CurrentGivenName
     - "Profil"."Fyzická osoba"."jméno" (Profile.PhysicalPerson.firstName)
   * - Datum narození
     - \http://eidas.europa.eu/attributes/naturalperson/DateOfBirth
     -
   * - Místo narození
     - \http://eidas.europa.eu/attributes/naturalperson/PlaceOfBirth
     -
   * - Země narození
     - \http://www.stork.gov.eu/1.0/countryCodeOfBirth
     -
   * - Pseudonym
     - \http://eidas.europa.eu/attributes/naturalperson/PersonIdentifier
     - "Mapování SeP"." SePBSI" (ServiceMapping.sepBsi) pro daný "Profil"."uživatelské jméno" (Profile.loginName), poznámka – BSI se generuje v CAAIS nové, nemigruje se z JIP/KAAS
   * - Zkratka subjektu
     - LegalEntityShortcut
     - "Subjekt"."zkratka" (Subject.shortcut)
   * - IČO subjektu
     - \http://eidas.europa.eu/attributes/legalperson/LEI
     - "Subjekt"."ič" (Subject.identificationNumber)
   * - Uživatelské jméno
     - Username
     - "Profil"."uživatelské jméno" (Profile.loginName)
   * - Titul před jménem
     - DegreeBefore
     - "Profil"."Fyzická osoba"."titul před" (Profile.PhysicalPerson.degreeBefore)
   * - Titul za jménem
     - DegreeAfter
     - "Profil"."Fyzická osoba"."titul za" (Profile.PhysicalPerson.degreeAfter)
   * - Přístupové role
     - AccessRoles
     - "Profil"."Přístupová role" (Profile.AccessRole)
       pouze ty, které jsou aktivní a mají aktivní přiřazení subjektu

       Pokud má profil přiřazeny Skupiny rolí nebo Business role, dotahují se přes ně odpovídající přístupové role. Dále se dotahují i delegované přístupové role přes "Vazební profil".

       V seznamu přístupových rolí se vrací pouze role pro daný AIS, do kterého se uživatel autentizuje.

       V atributu bude formát XML v base64, např. takto:

       .. code-block:: xml

          <AccessRoles>
              <AccessRoleCode>editor</AccessRoleCode>
              <AccessRoleCode>spravce</AccessRoleCode>
          </AccessRoles>
   * - Kód přístupové role
     - AccessRoleCode
     - "Přístupová role"."zkratka" (AccessRole.shortcut)
   * - Činnostní role
     - ActivityRoles
     - "Profil"."Činnostní role" (Profile.ActivityRole) – pouze ty, které jsou aktivní a mají aktivní přiřazení subjektu

       Pokud má profil přiřazeny Skupiny rolí nebo Business role, dotahují se přes ně odpovídající činnostní role a agendy. Dále se dotahují i delegované činnostní role a agendy přes "Vazební profil".

       V atributu bude formát XML v base64, např. takto:

       .. code-block:: xml

          <ActivityRoles>
              <Agenda>
                  <AgendaCode>K100</AgendaCode>
                  <ActivityRoleCode>CR1111</ActivityRoleCode>
                  <ActivityRoleCode>CR2222</ActivityRoleCode>
              </Agenda>
          </ActivityRoles>
   * - Kód agendy
     - AgendaCode
     - "Činnostní role"."Agenda"."kód" (ActivityRole.Agenda.code)
   * - Kód činnostní role
     - ActivityRoleCode
     - "Činnostní role"."kód" (ActivityRole.code)
   * - Email
     - \http://www.stork.gov.eu/1.0/eMail
     - "Profil"."email" (Profile.email)
   * - Telefon
     - \http://eidas.europa.eu/attributes/naturalperson/PhoneNumber
     - "Profil"."Telefon" (Profile.PhoneNumber)

       Vybere se první telefonní číslo s typem „mobilní“, tedy "Telefon"."Typ Telefonu"."kód" (PhoneNumber.PhoneNumberType.code) = 2. Pokud takové neexistuje, vybere se první telefonní číslo jiného typu. Řazení telefonů je podle databázového ID.

       Formát telefonního čísla je podle ITU-E.164 (např. +420777000000).
   * - Název subjektu
     - LegalEntityName
     - "Subjekt"."název" (Subject.name)
   * - Email subjektu
     - LegalEntityEmail
     - "Subjekt"."Kontakt"."Email"."adresa" (Subject.Contact.Email.address) kde "Email"."Typ emailu"."název" (Email.EmailType.name) = "Oficiální"
   * - Typ instituce
     - InstitutionType
     - "Subjekt"."Typ instituce"."kód" (Subject.InstitutionType.code)
   * - Osoba ztotožněna
     - PersonIdentified
     - "Profil"."Fyzická osoba"."osoba evidována v rob" (Profile.PhysicalPerson.personInRob)
   * - Statutární zástupce
     - IsStatutoryRepresentative
     - Atribut z datového modelu: "Profil"."statutární zástupce" (Profile.statutoryRepresentative), příznak (true/false), že je uživatel statutárním zástupcem daného subjektu.
   * - Datum úmrtí
     - DateOfDeath
     - "Profil"."Fyzická osoba"."datum úmrtí" (Profile.PhysicalPerson.deathDate)
   * - Doklady
     - DocumentIds
     - V CAAIS je pouze 1 doklad
       Doklad (+ atribut Typ)
       DocumentId (+ atribut Type)
       "Profil"."Fyzická osoba"."číslo dokladu" (Profile.PhysicalPerson.documentId)
       a
       "Profil"."Fyzická osoba"."druh dokladu" (Profile.PhysicalPerson.documentType)

       V atributu bude formát XML v base64, např. takto:

       .. code-block:: xml

          <DocumentIds>
              <DocumentId Type="ID">111</DocumentId>
              <DocumentId Type="P">222</DocumentId>
          </DocumentIds>
   * - Identifikátor OVM
     - PublicOrganizationIdentifier
     - "Subjekt"."kód ovm v rovm" (Subject.ovmInRovmCode)
   * - Identifikátor SPUÚ
     - AuthorizedPrivateEntityPersonalDataUserIdentifier
     - "Subjekt"."kód spuú" (Subject.spuuCode)
   * - UUID
     - LegalEntityUniqueIdentifier
     - "Subjekt"."unikátní identifikátor" (Subject.uniqueIdentifier)
   * - Autorizační token
     - TimeLimitedId
     - Technický atribut pro ukládání tokenů (neuveden v DM)


AIS do SAML requestu uvádí vybranou sadu z těchto atributů, které požaduje vrátit v SAML response. AIS může v SAML request definovat, zda požaduje vrátit atribut jako povinný nebo nepovinný. Pokud požaduje povinný atribut, na který ale nemá oprávnění, systém CAAIS v SAML response vrací chybovou zprávu o neúspěšném přihlášení.

.. _api_saml:attrs_aliasing:

Aliasy atributů
---------------

V konfiguraci jednotlivého AISu v systému CAAIS je možné definovat jeden atribut pomocí více aliasů (definováním ``Name`` a ``FriendlyName``) a v SAML request je možné si takový atribut vyžádat pomocí zadání těchto aliasů (např. atribut „Telefon“ je možné pak vyžádat zadáním *Name=http://eidas.europa.eu/attributes/naturalperson/PhoneNumber* nebo *Name=PhoneNumber* nebo *Name=Telefon* nebo *Name=Phone* atp.). Pokud je zadáno v requestu pro jeden atribut více aliasů, je v těchto elementech pak v response vrácena stejná hodnota.

Dále je možné v této konfiguraci AISu nastavit, jaké atributy z tabulky výše mají být v SAML response odeslány vždy, bez ohledu na to, zda si o ně AIS v SAML requestu explicitně požádá nebo ne.



.. _api_saml:loa:

Úroveň záruk (Level of Assurance)
=================================

..
  ToDo: LoA v NIA, odkaz na eIDAS

Úroveň LoA znamená míru důvěryhodnosti, s jakou byl uživatel ztotožněn a následně se autentizoval. V systému CAAIS se pracuje s těmito LoA:

.. list-table:: Hodnoty LoA
   :header-rows: 1

   * - LoA (cs)
     - LoA (en)
     - Identifikátor u notifikovaného IdP
     - Identifikátor u nenotifikovaného IdP
   * - nízká
     - low
     - ``http://eidas.europa.eu/LoA/low``
     - ``http://eidas.europa.eu/NotNotified/LoA/low``
   * - značná
     - substantial
     - ``http://eidas.europa.eu/LoA/substantial``
     - ``http://eidas.europa.eu/NotNotified/LoA/substantial``
   * - vysoká
     - high
     - ``http://eidas.europa.eu/LoA/high``
     - ``http://eidas.europa.eu/NotNotified/LoA/high``


Požadované LoA se uvádí v SAML requestu v atributu ``AuthnContextClassRef`` jako hodnota identifikátoru. CAAIS v požadavku nerozlišuje mezi identifikátorem pro notifikovaný a nenotifikovaný systém. V atributu ``Comparison`` (hodnoty ``exact``, ``minimum``, ``maximum`` nebo ``better``) se pak definuje způsob porovnávání požadované LoA a dostupné LoA. Pro SAML requesty odesílané do systému CAAIS se doporučuje hodnota ``minimum``.

V SAML response se ve stejném atributu ``AuthnContextClassRef`` pak vyplní skutečné LoA podle způsobu autentizace uživatele. V systému CAAIS je přiřazení úrovní záruk definováno pro NIA-IdP a CAAIS-IdP. Pokud se uživatel přihlásil přes NIA-IdP, je hodnota LoA z NIA – která je notifikovaným IdP – beze změny předána. Po přihlášení přes CAAIS-IdP, který není notifikovaným IdP, může být LoA až značná, je-li použita dvoufaktorové autentizace a uživatel byl s touto mírou záruky ztotožněn.


.. _api_saml:logout_url:

Odeslání LogoutRequest
======================

Pokud se uživatel chce z AIS odhlásit, ukončí AIS uživateli nejprve jeho sezení u sebe a následně vygeneruje SAML *LogoutRequest* a přesměruje uživatelův webový prohlížeč s tímto požadavkem pomocí zvoleného *binding* na endpoint CAAIS uvedený v autokonfiguraci. Podle volby uživatele CAAIS ukončí single sign-on session a přesměruje uživatele zpět do AIS na endpoint uvedený v konfiguraci AIS v CAAIS.

.. list-table::
   :name: api_saml:logout_endpoints
   :header-rows: 1

   * - Prostředí
     - Adresa
   * - testovací
     - https://rest-externalsaml2api.caais-test-ext.gov.cz/samlAuthnRequest
   * - provozní
     - https://rest-externalsaml2api.caais.gov.cz/samlAuthnRequest

Pokud jste připojeni do Centrálního místa služeb (CMS), použijete místo domény **gov.cz** doménu **cms2.cz**.


.. _api_saml:logout_request:

Definice LogoutRequest
----------------------

Níže je uvedena definice XML struktury pro nezakódovaný *LogoutRequest*:

.. list-table:: Popis jednotlivých atributů a elementů v *LogoutRequest*
   :name: api_saml:logoutrequest
   :header-rows: 1

   * - Atribut
     - Popis
   * - ``LogoutRequest``
     - Element obsahující vlastní atributy SAML requestu.
   * - ``AssertionConsumerServiceURL``
     - Obsahuje URL pro odpověď; URL musí být whitelistovaná v konfiguraci AIS v CAAIS.
   * - ``Destination``
     - URL endpointu CAAIS pro odhlášení (viz kapitola :ref:`api_saml:logout_url`). Z hodnoty atributu lze ověřit, že request je určen pro CAAIS.
   * - ``ID``
     - Jedinečné ID SAML requestu, který si definuje AIS. CAAIS v SAML response vrací stejnou hodnotu v atributu ``InResponseTo``.
   * - ``IssueInstant``
     - Datum a čas vygenerování SAML requestu.
       CAAIS z důvodu bezpečnosti ve chvíli zpracování ignoruje SAML requesty starší než 60 minut.
   * - ``ProtocolBinding``
     - Kterým binding má být zaslána zpět odpověď SAMLResponse (volitelné).
   * - ``Issuer``
     - Zkratka AIS uvedená v CAAIS.
   * - ``Signature``
     - Při *HTTP-POST binding*: Podpis XML dat requestu + certifikát pro ověření platnosti tohoto podpisu. Je nutné použít certifikát registrovaný u AIS v CAAIS.
   * - ``NameID``
     - Odhlašovaný uživatel.
   * - ``SessionIndex``
     - Identifikátor ukončované session na straně CAAIS, který byl předán v *AuthnRequest*. *Zatím neimplementováno.*

.. admonition:: Příklad SAML LogoutRequest (XML před zakódováním)
   :class: note

   .. literalinclude:: _static/xml/saml-logoutrequest.xml
      :language: xml


.. _api_saml:logout_response_url:

Příjem LogoutResponse
=====================

CAAIS odesílá odpověď na URL endpointu uvedenou v konfiguraci AIS (je možné mít uvedenu rozdílnou URL pro rozhraní Internet a CMS) – Na rozdíl od ``AuthnRequest`` není možné určit URL endpoint v samotném ``LogoutRequest``.


Definice LogoutResponse
-----------------------

Níže je uvedena definice XML struktury *LogoutResponse* po dekódování.

.. list-table:: Popis jednotlivých atributů a elementů v *LogoutResponse*
   :name: api_saml:logout_response
   :header-rows: 1

   * - Atribut
     - Popis
   * - ``IssueInstant``
     - Datum a čas vygenerování SAML response.
   * - ``Destination``
     - URL endpointu AIS po odhlášení. Z hodnoty atributu lze ověřit, že request je určen pro AIS.
   * - ``Issuer``
     - Identifikátor CAAIS ve funkci Identity Provider.
   * - ``Signature``
     - Při HTTP-POST Binding: Podpis XML souboru a certifikát pro ověření platnosti tohoto podpisu.
   * - ``Status`` ``StatusCode``
     - Indikace úspěchu či neúspěchu odhlášení.

.. admonition:: Příklad *LogoutResponse*
   :class: note

   .. literalinclude:: _static/xml/saml-logoutresponse.xml
      :language: xml


.. _saml_doc-core: https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
.. _saml_doc-bindings: https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf
.. _saml_doc-profiles: https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf
.. _saml_doc-metadata: https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf
.. _xml_doc-xmldsig: http://www.w3.org/TR/xmldsig-core1/
