# Travel Agency: Flights and Packages

A small Symfony 4.2 application (2019) for a travel agency back office. It lists flights and adds new ones through a JSON endpoint and jQuery front end, and has a work-in-progress page for building travel packages out of flights.

## Built on

The [Symfony 4.2](https://symfony.com) website skeleton (MIT) with Doctrine ORM, Twig, Form, Security and Swiftmailer bundles. The application code is in `src/Controller`, `src/Entity`, `templates/` and `public/js/`.

## What it contains

- **Doctrine entities** mapped to an existing MySQL schema: `Flights`, `Airline`, `Cities`, `Countries`, `Continents`, `Packages` and `Packageflight` (package-to-flight link)
- **`FlightController`**
  - `GET /flight`: flights page
  - `GET /flighFetch`: returns all flights as JSON, with origin/destination city names and airline name resolved
  - `POST /flighAdd`: creates a flight (origin, destination, start/end time, price, airline; class defaults to Economy, currency to USD)
  - `GET /flightAddForm`: standalone add-flight form
- **`PackageController`**: `GET /package` page that loads the flight list and shows a package form (name, description, flights); saving packages is not implemented
- **Front end:** `public/js/flight.js` and `public/js/package.js` render the data with jQuery AJAX into Bootstrap forms

## Stack

PHP 7.1+, Symfony 4.2, Doctrine ORM, Twig, MySQL, jQuery, Bootstrap.

## Running locally

```bash
composer install
# set DATABASE_URL in .env.local
php bin/console server:run
```

The repository has no migrations or SQL dump. The entities map onto an existing `travelAgency` database, so you need that schema (or generate one with `php bin/console doctrine:schema:create`) and some city and airline rows before adding flights.

## Structure

```
src/Controller/   FlightController, PackageController
src/Entity/       Doctrine entities
templates/        Twig views (flight, package, navbar)
public/js/        jQuery front-end logic
```
