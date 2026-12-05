# Silverstripe dashboard welcome quicklinks module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-dashboard-welcome-quicklinks.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-dashboard-welcome-quicklinks)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-dashboard-welcome-quicklinks/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-dashboard-welcome-quicklinks/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-dashboard-welcome-quicklinks/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-dashboard-welcome-quicklinks?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/dashboard-welcome-quicklinks/version)](https://packagist.org/packages/sunnysideup/dashboard-welcome-quicklinks)
[![License](https://poser.pugx.org/sunnysideup/dashboard-welcome-quicklinks/license)](https://packagist.org/packages/sunnysideup/dashboard-welcome-quicklinks)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/dashboard-welcome-quicklinks/d/monthly)](https://packagist.org/packages/sunnysideup/dashboard-welcome-quicklinks)


## TL;DR

### example

[Link to example.png](docs/en/example.png)

### Defaults

There is a Default implementation of this interface called `DefaultDashboardProvider`. You can extend this class and add your own methods to it.
However, if you do not want the default ones, you can turn it off like this:

```yml
Sunnysideup\DashboardWelcomeQuicklinks\Admin\DashboardWelcomeQuicklinks:
  use_default_dashboard_provider: false
```

You can add your own classes that implement the `DashboardWelcomeQuicklinksProvider` interface.

These classes should then have the following method:

```php

    public function provideDashboardWelcomeQuicklinks() : array
    {
        return
            [
                'MyGroupCode' => [
                    'Title' => 'Cool Stuff',
                    'SortOrder' => 12,
                    'Colour' => '#555777',
                    'IconClass' => 'font-icon-p-virtual',
                    'Items' => [
                        [
                            'Title' => 'Click here',
                            'Link' => 'https://docs.silverstripe.org',
                            'OnClick' => 'alert("Are you sure?")',
                            'Script' => '',
                            'Class' => 'more-item', // more item means that it is hidden by default
                            'IconClass' => 'font-icon-p-virtual',
                            'Target' => '_blank',
                        ],
                        [
                            'Title' => 'Click here',
                            'Link' => MyModelAdmin::class,
                        ],
                        [
                            'Title' => 'Just a note',
                        ],
                    ],
                ],
            ];

    }


```

You can do this in many different places as you see fit.

### default load of CMS

If you would like the dashboard to load by default, then you can add the code below.

```yml
SilverStripe\Admin\AdminRootController:
  default_panel: Sunnysideup\DashboardWelcomeQuicklinks\Admin\DashboardWelcomeQuicklinks
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/dashboard-welcome-quicklinks
```

### Configuration



In the `_config` folder you will find the `dashboard-welcome-quicklinks.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `dashboard-welcome-quicklinks.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
