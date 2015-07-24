# The big (scary) list of things to do

What we need to get done before GA.

## Bugs

* Fix logging of pointer adresses ([#492](https://github.com/letsencrypt/boulder/issues/492))
* Fix CORS headers ([#469](https://github.com/letsencrypt/boulder/issues/469))
* Use TCP to send StatsD metrics ([#468](https://github.com/letsencrypt/boulder/issues/468))
* Localized nonce state ([#463](https://github.com/letsencrypt/boulder/issues/463))
* Limit number of contacts per reg ([#445](https://github.com/letsencrypt/boulder/issues/445))
* Fix URL handling ([#437](https://github.com/letsencrypt/boulder/issues/437))
* Don't return internal server error for anything the user causes ([#344](https://github.com/letsencrypt/boulder/issues/344))
* OCSP-Update shouldn't update expired certificates ([#254](https://github.com/letsencrypt/boulder/issues/254))

## Compliance

* Enforce resource field ([PR#442](https://github.com/letsencrypt/boulder/pull/442), [#431](https://github.com/letsencrypt/boulder/issues/431))
* Update challenges to match spec ([PR#497](https://github.com/letsencrypt/boulder/pull/497), [#434](https://github.com/letsencrypt/boulder/issues/434))
* Allow HEAD for all resources ([#464](https://github.com/letsencrypt/boulder/issues/464))
* Asynchronous cert issuance ([#435](https://github.com/letsencrypt/boulder/issues/435))
* Enforce use of AMQPS ([#393](https://github.com/letsencrypt/boulder/issues/393)

## Features

* Multi-VA..? ([#321](https://github.com/letsencrypt/boulder/issues/321))
* Store IP addresses resolved during validation ([#440](https://github.com/letsencrypt/boulder/issues/440))
* Add HMAC based registration recovery ([#433](https://github.com/letsencrypt/boulder/issues/433))
* Add contact registration recovery ([#432](https://github.com/letsencrypt/boulder/issues/432))
* VA should retry validation ([#269](https://github.com/letsencrypt/boulder/issues/269))
* Allow client to specify validity period ([#268](https://github.com/letsencrypt/boulder/issues/268))
* Add verbose logging of request bodies ([#240](https://github.com/letsencrypt/boulder/issues/240))
* Generate CRL ([#232](https://github.com/letsencrypt/boulder/issues/232), [cfssl#43](https://github.com/cloudflare/cfssl/issues/43))
* Add debian weak key testing ([#157](https://github.com/letsencrypt/boulder/issues/157))
* Switch to MySQL by default ([#132](https://github.com/letsencrypt/boulder/issues/132))
* Add additional indicies for DB tables ([#127](https://github.com/letsencrypt/boulder/issues/127))
* Send and keep track of expiration emails ([#110](https://github.com/letsencrypt/boulder/issues/110), [#102](https://github.com/letsencrypt/boulder/issues/102))
* Handle SIGTERM gracefully for all services ([#77](https://github.com/letsencrypt/boulder/issues/77))
* Add WFE rate limiting ([#70](https://github.com/letsencrypt/boulder/issues/70))

## Tooling

* Append `?parseTime=true` to DB URI when using MySQL ([#242](https://github.com/letsencrypt/boulder/issues/242))
* Choose SQL migration tool + add documentation ([#111](https://github.com/letsencrypt/boulder/issues/111))
* Build a load testing tool ([#20](https://github.com/letsencrypt/boulder/issues/20))
* Add documentation for policy blacklist exclusion process
