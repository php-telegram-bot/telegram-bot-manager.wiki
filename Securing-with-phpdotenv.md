An easy way to keep your credentials safe, is to use [`vlucas/phpdotenv`](https://github.com/vlucas/phpdotenv/).

Here's how it works:
1. Install using composer

`composer require vlucas/phpdotenv`

2. Create a `.env` file outside of your public web folder, e.g.

```
|-- .env
|-- src (public facing web folder)
    |-- hook.php
|-- vendor
|-- composer.json
```

3. Enter environment variables to the `.env` file containing your credentials

```
# Bot vitals
BOT_API_KEY="123456789:abcdefghijklmnopqrstuvwxyz123456789"
BOT_NAME="My_Bot"
BOT_SECRET="super_secret_1"
BOT_WEBHOOK="https://mybot.com/hook.php"

# Database
DB_HOST="127.0.0.1"
DB_USER="mybot"
DB_PASS="super_secret_2"
DB_NAME="mybot"

# Bot optional
BOT_ADMIN=12345
```

4. Load `phpdotenv` and use the environment variables to set up your bot

```php
<?php
// src/hook.php

use Dotenv\Dotenv;
use TelegramBot\TelegramBotManager\BotManager;

require_once __DIR__ . '/../vendor/autoload.php';
(new Dotenv(__DIR__ . '/..'))->load();

try {
  $bot = new BotManager([
    // Vitals!
    'api_key' => getenv('BOT_API_KEY'),
    'botname' => getenv('BOT_NAME'),
    'secret'  => getenv('BOT_SECRET'),
    'webhook' => getenv('BOT_WEBHOOK'),

    // Optional extras.
    'admins'  => [(int) getenv('BOT_ADMIN')],
    'mysql'   => [
      'host'     => getenv('DB_HOST'),
      'user'     => getenv('DB_USER'),
      'password' => getenv('DB_PASS'),
      'database' => getenv('DB_NAME'),
    ],
  ]);

  $bot->run();
} catch (\Exception $e) {
  // Silence is golden!
}
```

5. Done!

(Remember, you can use this for all possible parameters, so be sure to check the [readme](https://github.com/noplanman/php-telegram-bot-manager/blob/master/README.md#set-extra-bot-parameters)!)