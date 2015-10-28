# Running the WordPress SEO Test Suite

WordPress SEO is using Travis CI to run its tests after every commit. Should you want to run the WordPress SEO in your local development area you can take the following steps.

## Running via command line

### Installation

Make sure you have [Composer](https://getcomposer.org/doc/00-intro.md#system-requirements) and [PHPUnit](http://phpunit.de/manual/current/en/installation.html) installed.

1. Set up the WordPress core test environment, following [Automated Testing instructions in the Core Handbook](https://make.wordpress.org/core/handbook/automated-testing/)
2. Set up the development copy of the plugin, following [setting up development copy instructions in the wiki](https://github.com/Yoast/wordpress-seo/wiki/Using-Composer#setting-up-development-copy)
3. Run `composer config-yoastcs` in the plugin's directory to set up PHP Code Sniffer settings.

### Execution

The following commands should now be used in plugin's directory:

 - `phpunit -c phpunit.xml` will run unit tests
 - `vendor/bin/phpcs` will run code style check

## Running via PhpStorm

### PHPUnit

1. Set up PHPUnit support, following [instructions in documentation](https://www.jetbrains.com/phpstorm/help/enabling-phpunit-support.html).
2. Create new run configuration via: _Run_ > _Edit Configurations_ > _Add New Configuration_ > _PHPUnit_
3. Set _Test Scope_ to _Defined in the configuration file_
4. Enable _Use alternative configuration file_ and point to `wordpress-seo/phpunit.xml` file location
5. Save configuration
6. Run configuration via _Run_ menu

#### PHPUnit with code coverage

1. Follow instructions for normal PHPUnit setup
2. Make sure you have Xdebug PHP extension enabled with `xdebug.coverage_enable` and `xdebug.extended_info`
3. Run configuration via _Run_ menu > _Run [configuration name] with coverage..._

### PHP Code Sniffer

1. Configure _Settings_ > _Languages & Frameworks_ > _PHP_ > _Code Sniffer_ > _PHP Code Sniffer (phpcs) path_ to point to `vendor/bin/phpcs` in the plugin.
2. Enable _Settings_ > _Editor_ > _Inspections_ > _PHP_ > _PHP Code Sniffer validation_
  1. Set _Severity_ to _Error_
  2. Set _Show warning as_ to desired level
  3. Set _Coding standard_ to _Yoast_ (make sure you had run `composer config-yoastcs` before this)

You will see results inline, together with other inspections.

### PHP Mess Detector

1. Configure _Settings_ > _Languages & Frameworks_ > _PHP_ > _Mess Detector_ > _PHP Mess Detector (phpmd) path_ to point to `vendor/bin/phpmd` in the plugin.
2. Enable _Settings_ > _Editor_ > _Inspections_ > _PHP_ > _PHP Mess Detector validation_
  1. Set _Severity_ to desired level
  2. Disable all _Options_
  3. Add _Custom ruleset_, pointing to `vendor/yoast/yoastcs/phpmd.xml`

You will see results inline, together with other inspections.

## Running Laps performance profiler

1. Install [Laps](https://github.com/Rarst/laps) plugin into WordPress installation, [with Composer](https://github.com/Rarst/laps#installation) or [built release download](https://github.com/Rarst/laps/releases)
2. The Laps output in WordPress Toolbar will show performance breakdown of current page
3. Laps has dedicated set of events for Yoast plugins (work in progress), events can be pull requested to [`Yoast_Events`](https://github.com/Rarst/laps/blob/master/src/class-yoast-events.php) class or suggested on [issue tracker](https://github.com/Rarst/laps/issues)

## Running via test script (_TODO outdated_)

1. Make sure you're on a (virtual) machine with PHP, MySQL, PEAR, [PHPUnit](http://phpunit.de/manual/current/en/installation.html) and [Git](http://git-scm.com/book/en/Getting-Started-Installing-Git) installed.
1. Open a terminal and navigate to the plugin root folder, `/wp-content/plugins/wordpress-seo`
1. Create a file with the contents of [this gist](https://gist.github.com/dannyvankooten/9249943) and name it  `tests.sh`
1. Run `bash tests.sh`. 

The script will then download the WordPress development suite, activate the plugin and run PHPUnit with the configuration included in the `phpunit.xml` file. It will also download and install [PHP_CodeSniffer](http://pear.php.net/package/PHP_CodeSniffer/) to check the code against the WordPress Code Standard.

### Script environment variables
After running the `tests.sh` script it will ask you for the following environment variables to test against.

**WP_MULTISITE**

*Possible values:* `0`, `1`

**WP_VERSION**

*Possible values:* `master`, `3.9`, `3.8` or any other valid develop.git.wordpress.org branch.


