[![License](https://img.shields.io/packagist/l/synolia/sylius-admin-notification-plugin.svg)](https://github.com/synolia/SyliusAdminNotificationPlugin/blob/main/LICENSE)
[![CI](https://github.com/synolia/SyliusAdminNotificationPlugin/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/synolia/SyliusAdminNotificationPlugin/actions/workflows/ci.yaml)
[![Version](https://img.shields.io/packagist/v/synolia/sylius-admin-notification-plugin.svg)](https://packagist.org/packages/synolia/sylius-admin-notification-plugin)
[![Total Downloads](https://img.shields.io/packagist/dt/synolia/sylius-admin-notification-plugin.svg)](https://packagist.org/packages/synolia/sylius-admin-notification-plugin)

<p align="center">
    <a href="https://sylius.com" target="_blank">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="https://media.sylius.com/sylius-logo-800-dark.png">
            <source media="(prefers-color-scheme: light)" srcset="https://media.sylius.com/sylius-logo-800.png">
            <img alt="Sylius Logo." src="https://media.sylius.com/sylius-logo-800.png">
        </picture>
    </a>
</p>

<h1 align="center">Admin Notification Plugin</h1>
<p align="center">Notification messages in your Sylius admin panel.</p>

## Features

* Add custom notification messages in your Sylius admin panel.
* Show list of notifications

## Requirements

|         | Version        |
|:--------|:---------------|
| PHP     | ^8.3           |
| Sylius  | ^2.2           |
| Symfony | ^7.4 \|\| ^8.0 |
| Node    | 22, 24 or 26   |

## Installation

1. Add the bundle and dependencies in your composer.json :

    ```shell
    composer require synolia/sylius-admin-notification-plugin
    ```

2. Import routing in your project `config/routes/synolia_sylius_admin_notification.yaml`:

    ```yaml
    synolia_sylius_admin_notification_plugin:
        resource: "@SynoliaSyliusAdminNotificationPlugin/config/routes/admin_routing.yaml"
        prefix: '%sylius_admin.path_name%'
    ```

3. Apply plugin migrations to your database:

    ```shell
    bin/console doctrine:migrations:migrate
    ```

## How to create a notification

### Send notification using Symfony notifier
```php
<?php

declare(strict_types=1);

namespace App\Notification;

use Symfony\Component\Notifier\Notification\Notification;
use Symfony\Component\Notifier\NotifierInterface;

final class SendTestNotification
{
    private NotifierInterface $notifier;

    public function __construct(NotifierInterface $notifier) {
        $this->notifier = $notifier;
    }

    protected function send(string $title, string $content): void
    {
        $notification = (new Notification($title, ['chat/admin_notification']))
            ->content($content);

        $this->notifier->send($notification);
    }
}
```

### Send notification using monolog handler

```yaml
monolog:
    channels: ['synolia_sylius_admin_notification']
    handlers:
        synolia_sylius_admin_notification:
            channels: [synolia_sylius_admin_notification]
            level: debug
            type: service
            id: Synolia\SyliusAdminNotificationPlugin\Handler\Monolog\AdminNotificationHandler
```

```php
<?php

declare(strict_types=1);

namespace App\EnvieDeFraiseBundle\Command;

use Psr\Log\LoggerInterface;

final class SendTestNotification
{
    private LoggerInterface $synoliaSyliusAdminNotificationLogger;

    public function __construct(LoggerInterface $synoliaSyliusAdminNotificationLogger) {
        $this->synoliaSyliusAdminNotificationLogger = $synoliaSyliusAdminNotificationLogger;
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $this->synoliaSyliusAdminNotificationLogger->critical('Notification message', [
            'context_1' => 'this is the first context',
            'context_2' => [
                'key' => 'val'
            ],
        ]);
    }
}
```

### Write logs as notification

```yaml
monolog:
    handlers:
        synolia_sylius_admin_notification:
            level: debug
            type: service
            id: Synolia\SyliusAdminNotificationPlugin\Handler\Monolog\AdminNotificationHandler
        main:
            type: fingers_crossed
            action_level: error
            handler: grouped
            channels: [ "!deprecation", "!sonata"]
            excluded_http_codes: [404, 405]
            buffer_size: 50 # How many messages should be saved? Prevent memory leaks
        grouped:
            type: group
            members: [ nested, deduplicated ]
        nested:
            type: stream
            path: "%kernel.logs_dir%/%kernel.environment%.log"
            level: debug
        deduplicated:
            type: deduplication
            handler: synolia_sylius_admin_notification
```

## Development

The plugin is developed and tested with the [Sylius Test Application](https://github.com/Sylius/TestApplication):

```shell
make install    # optionally: make install SYLIUS_VERSION=2.3.0 SYMFONY_VERSION=8.1
make phpunit
make serve      # Symfony local web server on the test application
```

See [How to contribute](CONTRIBUTING.md).

## License

This library is under the EUPL-1.2 license.

## Credits

Developed by [Synolia](https://synolia.com/).
