The bundle is covered by `PHPUnit` and functional `Codeception` tests.

Codeception executable runs them all:

```shell
composer install
vendor/bin/codecept run
```

Generate code coverage that is supported in **PhpStorm** and **coveralls.io**:

```shell
vendor/bin/codecept run --coverage-xml
```

Run particular test in a particular suite:

```shell
vendor/bin/codecept run functional CompileCest::getNoErrorIfAssetsAreDumped
```