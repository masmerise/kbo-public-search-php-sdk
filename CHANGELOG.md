# Changelog

All notable changes to `kbo-public-search-php-sdk` will be documented in this file.

## 2.0.0 - 2026-11-29

- Require PHP 8.6 (was 8.5).
- Use partial function application (`?` placeholders) where closures only forwarded their argument.
- Bump dev tooling minimums (PHPStan 2.3, Pint 1.32, PHPUnit 13.4) for PHP 8.6 syntax support.

## 1.0.0 - 2026-11-27

Initial release, implementing cookbook R018.08:

- `enterprises->find()` (ReadEnterprise)
- `enterprises->searchByPhoneme()` (ReadEnterpriseByPhoneme)
- `enterprises->searchByPhysicalPersonName()` (ReadEnterpriseByPhysicalPersonNameExactMatch)
- `enterprises->searchByCompanyName()` (ReadEnterpriseLegalPersonByCompanyNameExactMatch)
- `enterprises->searchByAuthorization()` (ReadEnterpriseByAuthorization)
- `establishments->find()` (ReadEstablishmentByEstablishmentNumber)
- `establishments->ofEnterprise()` (ReadEstablishmentByEnterpriseNumber)
- `establishments->searchByName()` (ReadEstablishmentByNameExactMatch)
- `establishments->searchByPhoneme()` (ReadEstablishmentByPhoneme)
- `establishments->searchByAuthorization()` (ReadEstablishmentByAuthorization)
- `enterprisesOrEstablishments->searchByAddress()` (ReadEnterpriseOrEstablishmentByAddress)
- `enterprisesOrEstablishments->searchByActivity()` (ReadEnterpriseOrEstablishmentByActivity)
- `streets->search()` (ReadStreetName)
- `codeLists->authorizationSearchCodes()` and `codeLists->metaCodeList()` (ReadCodeList)
