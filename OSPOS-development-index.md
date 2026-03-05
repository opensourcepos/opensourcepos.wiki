OSPOS is an open source application as evolution of [PHP Point Of Sale](https://github.com/daN4cat/PHP-Point-Of-Sale), when it used to be Open Source before it became a commercial application. Since that time the two applications diverged **OSPOS evolved in a robust application thanks to active contributors**, that small shops can use. [![GitHub version](https://badge.fury.io/gh/jekkos%2Fopensourcepos.svg)](https://badge.fury.io/gh/jekkos%2Fopensourcepos)
[![Translation status](https://translate.opensourcepos.org/widgets/opensourcepos/-/svg-badge.svg)](https://translate.opensourcepos.org/engage/opensourcepos/?utm_source=widget)

The overall of how to contribute are primary [creating issues](https://github.com/opensourcepos/opensourcepos/issues/new), sharing ideas in the [issue creation](https://github.com/opensourcepos/opensourcepos/issues/new)/[commenting](https://github.com/opensourcepos/opensourcepos/issues) or reporting bugs, **for code contributions, please read this** wiki page or for **impatient go to [Workflow Contributions (click here)](#workflow-contributions) section** directly

* [Tech: Installation](#tech-installation)
  * [Requirements: Software and Hardware](#requirements)
* [Tech: Architecture](#tech-architecture)
  * [1 - Architecture workflow](#1---architecture-workflow)
  * [2 - How to start development](#2---how-to-start-develop)
  * [3 - Database design and layout](#3---database-design-and-important-tables)
  * [Development Environment](OSPOS-Environment-Development)
* [Development help](#development-code-tips-and-help)
  * [Workflow Contributions](#workflow-contributions)
  * [Code and API Documentation](#code-and-api-documentation)
  * [About the Secure Controller and Controllers](#about-the-secure-controller-and-controllers)
  * [Using loaded object in new functions](#using-a-predefined-loaded-object-and-used-in-new-function)
  * [Invoking functions and making links dialogs](#how-to-invokes-that-function-with-anchor-as-a-modal-dialog-and-what-will-have-it)
  * [Translations and language](#always-use-translations-event-hardcoded-strings)

## Tech: Installation

The installation will depend of the kind of deployment which can be the cloud, a docker instance or a locally server. **Please refer to the [DOCS-USERS-Getting-Started-installations](DOCS-USERS-Getting-Started-installations) wiki page for normal install.** For Development install plese refers to the [Development Environment page wiki (click here)](OSPOS-Environment-Development) and then when ready go back here.

### Requirements

OSPOS is a web applications software, **two parts, a client rendering side and a server side**. So there's two kinds of requirements, those at the client browsing usage and those at the server runtime. ([For wiki page install (click here)](DOCS-USERS-Getting-Started-installations))

#### Client side requirements

**The hardware on which OSPOS will be consumed and used by employees**, could be any that runs Firefox or any modern web browser. Real install are in the server side (below the requirements, continue reading), there is the officially tested supported web browsers:

|name                                                 | minimal version | observations                         |
|---------------------------------------------------- | --------------- | ------------------------------------ |
|**firefox** or **palemoon**                          | 34(ESR) or 25   | Recommended and officially supported |
|chromium/chrome/iridium/comodo/coolnovo              | 40/40/?/?/?     | Recommended but does not perfom well |
|waterfox/seamonkey/netscape/piratebrowser/etc        | ?               | Not supported, but seems work |
|maxthon/safari/opera/midory/qupzilla/razen/others-etc| ?               | not supported, does not work |

#### Server side requirements

**The hardware where the PHP part will run**, could be any OS that runs php, mysql and the webserver. Inclusively can run on Android or RasberryPi hardware. After read this can go to ([wiki page install (click)](DOCS-USERS-Getting-Started-installations)) of if plans to developt, continue reading ...

|name         | software/hardware       | minimal version | recommended  | observations                                                                 |
|------------ | ----------------------- | --------------- | ------------ | ---------------------------------------------------------------------------- |
|webserver    | Apache2                 | 2.4             | 2.4          | Apache 2.4+ officially supported. Nginx also works (see LEMP wiki page)      |
|database     | MySQL or MariaDB        | 5.7 / 10.x      | 8.0 / 10.5+  | MySQL 5.7+ or MariaDB 10.x+ supported. Percona Server also compatible        |
|websoftware  | PHP                     | 8.1             | 8.3          | PHP 8.1-8.4 supported. PHP ≤7.4 NOT supported. Required extensions below.    |
|Machine      | PC/Mac/RaspberryPi      | 64-bit capable  | modern       | Recent hardware with enough RAM and fast storage recommended                 |

### Required PHP Extensions
- `php-json` - JSON data handling
- `php-gd` - Image processing
- `php-bcmath` - Arbitrary precision math
- `php-intl` - Internationalization support
- `php-openssl` - SSL/TLS encryption
- `php-mbstring` - Multibyte string support
- `php-curl` - HTTP requests
- `php-xml` - XML processing

Please refers to the [DOCS-USERS-Getting-Started-installations](DOCS-USERS-Getting-Started-installations) wiki page for normal install. For Development install please refers to the [Development Environment page wiki (click here)](OSPOS-Environment-Development) and then when ready go back here.

## Tech: Architecture

This software is about using **MySQL DBMS as database** and **Apache2** as a webserver.

  * [1 - Architecture workflow](#1---architecture-workflow)
  * [2 - How to start to develop](#2---how-to-start-develop)
  * [3 - Database desing and layout](#3---database-design-and-important-tables)
  * [Development code tips and help](#development-code-tips-and-help)
  * [Using loaded object in new functions](#using-a-predefined-loaded-object-and-used-in-new-function)
  * [Invoking functions and making links dialogs](#how-to-invokes-that-function-with-anchor-as-a-modal-dialog-and-what-will-have-it)
  * [Translations and laguajes](#always-use-translations-event-hardcoded-strings)

OSPOS is a project **based on CodeIgniter 4**, so a good starting point to understand the architecture of the software is to read a [CodeIgniter 4 tutorial](https://codeigniter4.github.io/userguide4/tutorial/index.html).

Among `CodeIgniter 4`, also has usage of some other web software technologies such like `JQuery` and `Bootstrap`, 
please read the section [2 - How to start develop](#2---how-to-start-development) of this page wiki to learn how to start the development environment. But first we will discuss the architecture workflow.

### 1 - Architecture workflow

The code makes use of the architecture pattern called `Model-View-Controller` (MVC) which is managed by the `CodeIgniter 4` 
framework, which we will call CI4 for short from here. It's important that you get accustomed to the directory names 
like `Controllers`, `Models`, `Views` and what they are about.

Take a read of [CodeIgniter 4 documentation](https://codeigniter4.github.io/userguide4/) to understand how controllers, models and views work together. `CodeIgniter 4` uses a routing table that maps an URL to a method in a controller and a view.

Some small modifications were done that sit on top of the default routing logic

* autoload the models
* execute any filters, 
* load class and/or controllers. 

This means that first load config model and later the filters that tracks and checks session and routing so the configuration instance are available for all the environment.

**About models**

All the models are loaded automatically. The load order is described in the autoload config file. Not all the models query the DB, the `enums/Routing` model is a purely a class eg.

**About controllers**

After reading [controllers in CodeIgniter 4](https://codeigniter4.github.io/userguide4/incoming/controllers.html) 
there's two important controllers in OSPOS mvc:

* the `BaseController` checks the employee/session and defines methods to implement in other controllers
* the `Login` controller that by using callback performs username so then password check to log in to application

Each controller has its own view directory.

**About filters**

So in fact, after reading [filters in CodeIgniter 4](https://codeigniter4.github.io/userguide4/incoming/filters.html), 
there are filters in the OSPOS:

* a load config filter so the configuration settings are available to developer as CI config array part
* a db logging facility, if enabled from config file, will log all the sql queries.
* a env dot file, from application config, if found a `.env` filename for docker installation devel.

### 2 - How to start Development

In order to start to develop first must understand how to use a git workflow, then how to work a server-client web software (take care of the request and response concepts) and read the specific [Development Environment documentation](OSPOS-Environment-Development) for. Please follow the next steps in short:

So then you will need:

1. Install `git`, `npm`, `composer`, `apache`, `mysql`, `php` and a web browser with good debugging tools.
2. Understand the web client-server concepts of `request` and `response`
3. Understand the `CodeIgniter 4` applications framework at https://codeigniter4.github.io/userguide4/
4. Clone the repository 
5. Read the [Development Environment documentation](OSPOS-Environment-Development).
6. Start coding with the [Development coding tips and help](#development-code-tips-and-help)
7. To debug errors, please read [OSPOS DEVEL: Error Logging How to](OSPOS-DEVEL-for-Error-Logging-in-OSPOS)

IF you don want to do that can try a local installation deploy and sync with git only the changes.

Extended info about tunning some related info of how to start the different parts of the software needs can be fount in the [Development Environment page wiki (click here)](OSPOS-Environment-Development)

Now with development environment in tune, start to code with the [Development code tips and help (section below)](#development-code-tips-and-help).

### 4 - Database Design and important tables: 

WIP: database structure info and some tips must be necessary if plans to make new features close to the infrastructure.

## Development code tips and help

Before you read this section, remember that must take care of the information in the [Technology and Architecture](#tech-architecture) section above. Some important information to start coding and make usefully changes in the project:

  * [Workflow Contributions](#workflow-contributions)
  * [Code and API Documentation](#code-and-api-documentation)
  * [About the Secure Controller and Controllers](#about-the-secure-controller-and-controllers)
  * [Get information about current user: The Employee](#get-information-about-current-user-the-employee)
  * [Using loaded object in new functions](#using-a-predefined-loaded-object-and-used-in-new-function)
  * [Invoking functions and making links dialogs](#how-to-invokes-that-function-with-anchor-as-a-modal-dialog-and-what-will-have-it)
  * [Translations and laguajes](#always-use-translations-event-hardcoded-strings)
* Technical Development Specifications:
    * [Localisation](https://github.com/opensourcepos/opensourcepos/wiki/Localisation-support)
    * [Menu and Permissions](https://github.com/opensourcepos/opensourcepos/wiki/Menu-and-Permissions)
    * [Sales](https://github.com/opensourcepos/opensourcepos/wiki/Sales)
    * [Taxes](https://github.com/opensourcepos/opensourcepos/wiki/Taxes)
    * [Work Orders](https://github.com/opensourcepos/opensourcepos/wiki/Work-Orders)
    * [Items](https://github.com/opensourcepos/opensourcepos/wiki/Items)
    * [Item Kits](https://github.com/opensourcepos/opensourcepos/wiki/Item-Kits)
    * [Purchasing](https://github.com/opensourcepos/opensourcepos/wiki/Purchasing)

### Workflow Contributions

Contributions can be done in by creating pull requestes. These pull are accepted once any developer approves and all requested changes are performed. One should try to adhere to coding standards and guidelines as described in this document.

![](https://s3.amazonaws.com/github-images/blog/2012/easy-pull-request-creation.png)

After pushing a branch to GitHub, you (and only you) will see that branch at the top of your repo’s page, Next to this some **buttons to create a Pull Request for it or compare it with master** will be visible. Also an interface to select branches and source/destination targets will be shown. Make sure to use the branch on the opensourcepos repository as target destination.

Remember that if you made all the changes in the master branch of your repository, that it should not contain any extra commits unrelated to the changes you want to contribute. If not, try to make a branch from the top commit and re-send a new pull request from there.

### Code and API Documentation

OSPOS generates code documentation automatically using PHPDoc. Code documentation can be generated in your local repo if needed.

Read the [CodeIgniter 4 user guide](https://codeigniter4.github.io/userguide4/) for framework documentation. The project follows PSR-12 code formatting standards.

### About the BaseController and Controllers

The `BaseController` loads the `Employee` model, verifies the login in database and not in session object.

All the controller/calls to modules have preloaded and extend from `BaseController` so 
after that the module access are checked and each module represents a controller. For more info about controllers API check code documentation.

### Get information about current user: the employee

The `BaseController` loads the `Employee` model and all the controller/calls to modules have preloaded that, 
so to get info from current user (a employee logged in) is as simple as:

`$employee_object = $this->Employee->get_logged_in_employee_info();`

By example to get the current employee id are incorrect taken from the session object, 
the correct way is:

`$employee_id = $this->Employee->get_logged_in_employee_info()->person_id;`

To save memory it's recommended:

```php
$employee = $this->Employee->get_logged_in_employee_info();
$employee_id = $employee->person_id;
```

to avoid multiple object call and work in pure ram.

### Using a predefined loaded object and used in new function

Lest take a defined function/member and will use it, as example the `change_password` in `Home` controller,
remember that we have already a instance of the `Employee` model (the user) thanks to `Secure_Controller` 
and all the controllers will extends that controller, so we will get info of the user and defined that funtion
and sanitize values before load in a modal dialog form:

``` php
    /* **
    Loads required and permit the change password form in popup or normal, depends of how are invoqued
    */
    public function change_password($employee_id = -1)
    {
        $person_info = $this->Employee->get_info($employee_id);		// obtain and retrieve current user info
        foreach(get_object_vars($person_info) as $property => $value)	// parse each propiety of the information
        {
            $person_info->$property = $this->xss_clean($value);		// each input will be sanitized due security
        }
        $data['person_info'] = $person_info;				// refill that information now secured
        $this->load->view('employees/form_change_password', $data);	// load a form and parse the information
    }
```

### How to invoke a function with anchor as a modal dialog

This fuction/member `change_password` was called in home or employee controllers with a especial CSS class, that 
makes the load of the form html a modal dialog, lest see :

``` php
echo anchor('home/change_password/'.$user_info->person_id, $user_info->first_name, array('class' => 'modal-dlg', 'data-btn-submit' => 'Submit', 'title' => 'Password'));
```

The function `change_password` was defined at home controller, then the `anchor` will raise a modal dialog css with 
the following features:

* links point to the `home/change_pasword/<id>` 
* where `<id>` will be `$user_info->person_id` from vars parsed in controller
* the link anchor will have the text `Jhon` extracted from `$user_info->first_name` from vars parsed
* the anchor have extra definitions parsed as array:
* the `class` named `modal-dlg` are defined so when click not will redirected, event will popup as dialog
* the second extra definition indicates that this dialog will have a "submit" button named "Submit"
* the last extra definition indicates a title for the modal dialog

Take in consideration as example if you change the class name the form loading will not be 
as a dialog, will load as new page.

### Always use translations event hardcoded strings

It's important that always used the language translation functions 
[![Translation status](https://translate.opensourcepos.org/widgets/opensourcepos/-/svg-badge.svg)](https://translate.opensourcepos.org/engage/opensourcepos/?utm_source=widget), as example 
event put "Password" as a title, the correct way is: `$this->lang->line('employees_change_password')`
so the code will look as:

``` php
echo anchor('home/change_password/'.$user_info->person_id, $user_info->first_name, array('class' => 'modal-dlg', 'data-btn-submit' => $this->lang->line('employees_save'), 'title' => $this->lang->line('employees_change_password')));
```

That `employees_change_password` and `employees_save` strings are defined in a php array named `lang` (that's why -> lang access), 
of the file in `app/Language` directory, the file will be named always `<controllername>.php` 
in this case its: `app/Language/en/Employees.php`.
Each file is inside a directory with the language code, as example for Spanish the directory is `es` 
so the file is in `app/Language/es/Employees.php` and the strings ARE part of the lang array.
So in conclusion you must use the lang strings defined here for each frontend message string to the user. 
Of course only predefined strings, please follow this document to learn about managing lang strings.

# See also

* [Error logging in OSPOS](OSPOS-DEVEL-for-Error-Logging-in-OSPOS)
* Technicall Development Specifications:
    * [Localisation](https://github.com/opensourcepos/opensourcepos/wiki/Localisation-support)
    * [Menu and Permissions](https://github.com/opensourcepos/opensourcepos/wiki/Menu-and-Permissions)
    * [Sales](https://github.com/opensourcepos/opensourcepos/wiki/Sales)
    * [Taxes](https://github.com/opensourcepos/opensourcepos/wiki/Taxes)
    * [Work Orders](https://github.com/opensourcepos/opensourcepos/wiki/Work-Orders)
    * [Items](https://github.com/opensourcepos/opensourcepos/wiki/Items)
    * [Item Kits](https://github.com/opensourcepos/opensourcepos/wiki/Item-Kits)
    * [Purchasing](https://github.com/opensourcepos/opensourcepos/wiki/Purchasing)