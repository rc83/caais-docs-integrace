====
Úvod
====

Účelem tohoto dokumentu je popsat technické detaily uživatelské autentizace do agendových informačních systémů (AIS), které jsou registrovány v systému CAAIS. Uživatel používá přihlašovací údaje do systému CAAIS-IdP (modul interního IdP CAAIS), který zde plní funkci autentizačního informačního systému dle § 56a zákona č. 111/2009 Sb., o základních registrech.

Komunikace a předávání údajů o uživateli je prováděna pomocí protokolu SAML 2.0, který se využívá pro výměnu autentizačních a autorizačních dat. Prostřednictvím SAML 2.0 protokolu se v rámci přesměrovávání uživatele mezi AIS a CAAIS předává definovaná sada atributů (viz kapitola :ref:`api_saml:response_attrs`), která je podmnožinou všech atributů, které jsou o uživateli (identitě) v systému CAAIS-IdP vedeny. Při autentizaci SAML protokolem se ani nevolají žádné další webové služby CAAIS (např. editační) pro získání ostatních atributů.

Standard
========

1. `Assertions and Protocols for the OASIS Security Assertion Markup Language (SAML) V2.0 <saml_doc-core_>`_
2. `Bindings for the OASIS Security Assertion Markup Language (SAML) V2.0 <saml_doc-bindings_>`_
3. `Profiles for the OASIS Security Assertion Markup Language (SAML) V2.0 <saml_doc-profiles_>`_
4. `Metadata for the OASIS Security Assertion Markup Language (SAML) V2.0 <saml_doc-metadata_>`_

Další dokumenty se včetně XSD deskriptorů se nacházení v `on-line repozitáři OASIS Open <https://docs.oasis-open.org/security/saml/v2.0/>`_.

.. _saml_doc-core: https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
.. _saml_doc-bindings: https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf
.. _saml_doc-profiles: https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf
.. _saml_doc-metadata: https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf
