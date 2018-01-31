The AssetApi uses PHPUnit for unit and integration testing.

To ensure that your current AssetApi is working follow these steps:

```shell
$ vagrant ssh
$ cd /var/www/asset_api
$ sudo phpunit -c build/phpunit.xml
```