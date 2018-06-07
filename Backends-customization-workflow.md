# How to add new custom module 

- Custom Drupal modules can be added under `backend-donations` and `backend-gifts` services. 
- Custom Drupal modules must be added under `web/modules/custom/` directory of backend services.

## Instructions

### Generate custom Druapl module for `backend-donations` service using Drupal concole

1. Go to project's root directory.
2. Run `docker-compose exec be_donations ./vendor/bin/drupal generate:module --module-path="modules/custom"` and follow the interactive prompt.

### Generate custom Druapl module for `backend-gifts` service using Drupal concole

Go to project's root directory.

Run `docker-compose exec be_gifts ./vendor/bin/drupal generate:module --module-path="modules/custom"` and follow the interactive prompt.

Drupal console documentation can be checked [here](https://hechoendrupal.gitbooks.io/drupal-console/en/commands/generate-module.html)

# How to add new contrib module

Needs to be defined

# How to alter existing Falcon backend logic

Falcon related modules reside in `modules/falcon` directory and developer must never edit and customize code in it. All Falcon related modules provide (should be providing) standard Drupal API ways of overriding existing functionality, logic or features. 

## Instructions

1. Find the piece of code you would like to alter under `modules/falcon` directory. 
2. Identify how it is implemented and find relevant ways to override/alter the implementation.
3. Create new or edit existing custom Drupal module under `modules/custom` directory to override and implement your custom implementation of existing Falcon code. 

Also there are many ways to override existing Drupal module implementations, here is short list of common APIs used to override different parts of the system:

* [Altering existing services, providing dynamic services](https://www.drupal.org/docs/8/api/services-and-dependency-injection/altering-existing-services-providing-dynamic-services)
* [Altering existing routes and adding new routes based on dynamic ones](https://www.drupal.org/docs/8/api/routing-system/altering-existing-routes-and-adding-new-routes-based-on-dynamic-ones)
* [Hooks API](https://api.drupal.org/api/drupal/core%21core.api.php/group/hooks/8.5.x)

# How to work with Drupal configs

All Falcon based projects might have different configurations and in order to manage those configurations and prevent conflicting with Falcon's default configuration all developers should use [config_split](https://www.drupal.org/project/config_split) module. Config split module gives us ability to define custom/project specific configurations and export/import them safely. 

# Instructions