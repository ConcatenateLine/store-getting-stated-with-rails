# Ruby on Rails Learning Project

This project follows the official Ruby on Rails Guides (or a similar tutorial) to learn core RoR concepts through hands-on implementation. It starts with a basic Products CRUD application and progresses to advanced topics like authentication, caching, testing, and deployment.

## Learning Schedule

- [x] [Introduction](#introduction)
- [x] [Rails Philosophy](#rails-philosophy)
- [x] [Creating a New Rails App](#creating-a-new-rails-app)
  - [x] [Prerequisites](#prerequisites)
  - [x] [Creating Your First Rails App](#creating-your-first-rails-app)
  - [x] [Directory Structure](#directory-structure)
  - [x] [Model-View-Controller Basics](#model-view-controller-basics)
- [x] [Hello, Rails!](#hello-rails-bang)
  - [x] [Autoloading in Development](#autoloading-in-development)
- [x] [Creating a Database Model](#creating-a-database-model)
  - [x] [Database Migrations](#database-migrations)
  - [x] [Running Migrations](#running-migrations)
- [x] [Rails Console](#rails-console)
- [x] [Active Record Model Basics](#active-record-model-basics)
  - [x] [Creating Records](#creating-records)
  - [x] [Querying Records](#querying-records)
  - [x] [Filtering & Ordering Records](#filtering-ordering-records)
  - [x] [Finding Records](#finding-records)
  - [x] [Updating Records](#updating-records)
  - [x] [Deleting Records](#deleting-records)
  - [x] [Validations](#validations)
- [x] [A Request's Journey Through Rails](#a-request-s-journey-through-rails)
- [x] [Routes](#routes)
  - [x] [Parts of a URL](#parts-of-a-url)
  - [x] [HTTP Methods and Their Purpose](#http-methods-and-their-purpose)
  - [x] [Rails Routes](#rails-routes)
  - [x] [Routes Command](#routes-command)
- [x] [Controllers & Actions](#controllers-actions)
  - [x] [Making Requests](#making-requests)
  - [x] [Instance Variables](#instance-variables)
  - [x] [CRUD Actions](#crud-actions)
  - [x] [Showing Individual Products](#showing-individual-products)
  - [x] [Creating Products](#creating-products)
  - [x] [Editing Products](#editing-products)
  - [x] [Deleting Products](#deleting-products)
- [x] [Adding Authentication](#adding-authentication)
  - [x] [Adding Log Out](#adding-log-out)
  - [x] [Allowing Unauthenticated Access](#allowing-unauthenticated-access)
  - [x] [Showing Links for Authenticated Users Only](#showing-links-for-authenticated-users-only)
- [x] [Caching Products](#caching-products)
- [x] [Rich Text Fields with Action Text](#rich-text-fields-with-action-text)
- [x] [File Uploads with Active Storage](#file-uploads-with-active-storage)
- [x] [Internationalization (I18n)](#internationalization-i18n)
- [x] [Adding In Stock Notifications](#adding-in-stock-notifications)
  - [x] [Basic Inventory Tracking](#basic-inventory-tracking)
  - [x] [Adding Subscribers to Products](#adding-subscribers-to-products)
  - [x] [In Stock Email Notifications](#in-stock-email-notifications)
  - [x] [Extracting a Concern](#extracting-a-concern)
  - [x] [Unsubscribe Links](#unsubscribe-links)
- [x] [Adding CSS & JavaScript](#adding-css-javascript)
  - [x] [Propshaft](#propshaft)
  - [x] [Import Maps](#import-maps)
  - [x] [Hotwire](#hotwire)
- [x] [Testing](#testing)
  - [x] [Fixtures](#fixtures)
  - [x] [Testing Emails](#testing-emails)
- [x] [Consistently Formatted Code with RuboCop](#consistently-formatted-code-with-rubocop)
- [x] [Security](#security)
- [x] [Continuous Integration with GitHub Actions](#continuous-integration-with-github-actions)
- [x] [Deploying to Production](#deploying-to-production)
  - [x] [Adding a User to Production](#adding-a-user-to-production)
  - [x] [Background Jobs using Solid Queue](#background-jobs-using-solid-queue)
- [x] [What's Next?](#what-s-next-questionmark)

## Setup Instructions

This README documents the steps to get the application up and running for learning purposes.

### Ruby Version

Use Ruby 3.1+ (check `.ruby-version` file in the project root).

### System Dependencies

- Install Ruby (via rbenv, RVM, or system package manager).
- Install Bundler: `gem install bundler`.
- PostgreSQL or SQLite (configured in `config/database.yml`).

### Configuration

- Copy `config/database.yml.example` to `config/database.yml` and update credentials if needed.
- Set up secrets: `rails secret` or use `config/credentials.yml.enc`.

### Database Creation

Run `rails db:create` to create the development and test databases.

### Database Initialization

Run `rails db:migrate` to apply migrations (e.g., creating the Products table).
Seed data: `rails db:seed` (if seeds are added).

### How to Run the Test Suite

- Install dependencies: `bundle install`.
- Run tests: `bundle exec rails test` or `rspec` if using RSpec.
- For system tests: `rails test:system`.

### Services

- No external services initially, but later chapters may add job queues (Solid Queue) or caching (Redis).

### Deployment Instructions

See the [Deploying to Production](#deploying-to-production) section in the learning schedule for details. Use Kamal or similar for deployment.

For more on Rails, refer to the [official guides](https://guides.rubyonrails.org/).
