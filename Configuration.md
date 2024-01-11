## Configuring the Autodocs Service

Autodocs expects an `autodocs` entry in the main app configuration, with a few required settings:

- `templates_dir`: where to find .tpl files that may be used as page templates. The use of templates is not mandatory, but it can be helpful to facilitate content layout updates without having to change page classes.
- `cache_dir`: `.json` files in this directory will be automatically registered as a **DataFeed** object within the main Autodocs service.
- `pages`: an array with classes that should be registered as Buildable Pages.
- `storage`: (Optional) a class that implements StorageInterface, able to handle filesystem access to save and retrieve files.

## Example Configuration with Minicli Apps

The following configuration can be used to set up Autodocs within [Minicli](https://docs.minicli.dev) applications.

```php
<?php

declare(strict_types=1);

use Autodocs\Page\ExamplePage;

return [
    'autodocs' => [
        // Pages to Build
        'pages' => [
            ExamplePage::class
        ],
        // Build Output Folder
        'output' => envconfig('AUTODOCS_OUTPUT', __DIR__.'/../storage/content'),
        // Cache Folder - where to look for cache json files
        'cache_dir' => envconfig('AUTODOCS_CACHE', __DIR__.'/../storage/cache'),
        // Templates directory
        'templates_dir' => envconfig('AUTODOCS_TEMPLATES', __DIR__.'/../storage/templates')
    ]
];

```