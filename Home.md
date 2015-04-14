# Brassica Information Portal

## Setting up the development environment

A development environment will enable you to run a local copy of BIP, perform development work and introduce changes in the database.

### Basic requirements and configuration

Brassica Information Portal is a Ruby on Rails 4 application. The base requirements for setting up and operating a local deployment are given below:

* Ruby (MRI) 2.2.0 or later
* PostgreSQL 9.1 or later (local server): postgresql, libpq-dev
* Elasticsearch 1.4.3, Java 7

In order to set up a development environment, first install Ruby and PostgreSQL in a manner appropriate to your system, then clone the GIT repository to your local computer. You need to configure your Rails application deployment - as a minimum, you need to set up `conf/database.yml` to point to your local database instance (see [http://guides.rubyonrails.org/configuring.html](http://guides.rubyonrails.org/configuring.html) for detailed instructions on how to do this.

To setup an ElasticSearch server, see instruction in the main README file: https://github.com/eSpectrum-IT/brassica

### Preparing development database version

* As mentioned before, you need to have the elastic search server up and running, so please install it and run:
  * `sudo service elasticsearch start` (or an equivalent in your OS)
* `rake app:bootstrap` (and say yes. when prompted)

Now, you are ready to run the local development server and it should work. In ase you'd also like to run `rspec` specification tests, you need to:

* `rake db:test:prepare` (this will reuse development db schema, not data, for your test suite)
* `rspec`

In any case when Ruby complains about `rake` version or similar, it might help to prepend all `rake` or `rspec` calls with `bundle exec` "localization", like:
* `bundle exec rake db:test:prepare`

### Importing and curating the CropstoreDB dump

***WARNING*** The instruction below is obsolete and you don't need it anymore. It is left here for archiving :).

Importing the CropstoreDB data as a development environment in BIP requires a sequence of actions which are described below. As a starting point, the database has been converted into a PostgreSQL dump and is included in the application tree (as `db/cropstore_web_pg.dump`). In the course of the project we are preparing a set of curation tasks which convert the existing data to match the updated model. To import and curate the database, do the following:

* bootstrap the database: `rake db:drop db:create`
* Import the CropstoreDB dump into your empty PostgreSQL database: `pg_restore -O -d brassica_development -U <username> db/cropstore_web_pg.dump`. Note that you need to replace `brassica_development` with the name of your PostgreSQL database as specified in `database.yml`.
* Perform initial curation:
  * `bin/rake curate:purge_empty_tables`
  * `bin/rake curate:purge_empty_columns`
  * `bin/rake curate:purge_placeholder_records`
* Add Rails migration stack table to the DB and populate it with initial values: `psql -f db/prepare_db.sql brassica_development` (again, replace `brassica_development` with the name of your DB).
* Run the remaining migrations: `rake db:migrate`
* Bootstrap the plant taxonomy: `rake obo:taxonomy`
* Now you need to have the elastic search server up and running, so pleas install it and run:
  * `sudo service elasticsearch start` (or an equivalent in your OS)
  * `rake environment elasticsearch:import:all`
* Run additional curation tasks:
  * `bin/rake curate:plant_taxonomy`
  * `bin/rake curate:fix_sny1`
  * `bin/rake curate:add_missing_plant_parts`