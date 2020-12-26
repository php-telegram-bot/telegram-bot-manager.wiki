This library is still under heavy development, so some changes will break backwards compatibility (BC).
We try to keep breaking changes to a minimum, but also try to create the best solution for any given situation.

Here is a list of BC breaking changes in each version.

## [1.6.0][1.6.0-changelog]
### Remove `BotManager::initLogging()`

*Before:* Logging was defined in the parameter array passed to the `BotManager` constructor:
```php
new BotManager([
    ...
    'logging' => [
        'debug'  => '/path/to/php-telegram-bot-debug.log',
        'error'  => '/path/to/php-telegram-bot-error.log',
        'update' => '/path/to/php-telegram-bot-update.log',
    ],
    ...
]);
```

*Now:* Logging must be [initialised directly](https://github.com/php-telegram-bot/core/blob/master/doc/01-utils.md#logging) with any PSR-3 compliant logger.

## [1.0.0][1.0.0-changelog]
### Namespace and package name changed
*Before:*
- Namespace: `NPM\TelegramBotManager`
- Packagist: `noplanman/telegram-bot-manager`

*Now:*
- Namespace: `TelegramBot\TelegramBotManager`
- Packagist: `php-telegram-bot/telegram-bot-manager`

## [0.44.0][0.44.0-changelog]
### Parameter structure changed
The structure of the parameter array passed to the `BotManager` constructor has changed.
Best compare the before and after versions to see what's different.

[*Before*][0.44.0-structure-before]: Most parameters were only 1 level deep:
```php
$params = [
    'webhook'         => 'https://example.com/manager.php',
    'certificate'     => __DIR__ . '/server.crt',
    'max_connections' => 20,
    'download_path'   => __DIR__ . '/Download',
    'upload_path'     => __DIR__ . '/Upload',    
];
```
[*Now*][0.44.0-structure-now]: Parameters are grouped more logically.
```php
$params = [
    'webhook' => [
        'url'             => 'https://example.com/manager.php',
        'certificate'     => __DIR__ . '/server.crt',
        'max_connections' => 20,
    ],
    'paths'   => [
        'download' => __DIR__ . '/Download',
        'upload'   => __DIR__ . '/Upload',
    ],
];
```

[1.6.0-changelog]: https://github.com/php-telegram-bot/telegram-bot-manager/blob/master/CHANGELOG.md#160---2020-12-26 "Changelog for 1.6.0"
[1.0.0-changelog]: https://github.com/php-telegram-bot/telegram-bot-manager/blob/master/CHANGELOG.md#100---2017-05-08 "Changelog for 1.0.0"
[0.44.0-changelog]: https://github.com/php-telegram-bot/telegram-bot-manager/blob/master/CHANGELOG.md#0440---2017-05-05 "Changelog for 0.44.0"
[0.44.0-structure-before]: https://github.com/php-telegram-bot/telegram-bot-manager/tree/0.43.0#set-extra-bot-parameters "Parameter structure before"
[0.44.0-structure-now]: https://github.com/php-telegram-bot/telegram-bot-manager/tree/0.44.0#set-extra-bot-parameters "Parameter structure now"