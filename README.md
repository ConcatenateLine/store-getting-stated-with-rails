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
- [ ] [Adding Authentication](#adding-authentication)
  - [ ] [Adding Log Out](#adding-log-out)
  - [ ] [Allowing Unauthenticated Access](#allowing-unauthenticated-access)
  - [ ] [Showing Links for Authenticated Users Only](#showing-links-for-authenticated-users-only)
- [ ] [Caching Products](#caching-products)
- [ ] [Rich Text Fields with Action Text](#rich-text-fields-with-action-text)
- [ ] [File Uploads with Active Storage](#file-uploads-with-active-storage)
- [ ] [Internationalization (I18n)](#internationalization-i18n)
- [ ] [Adding In Stock Notifications](#adding-in-stock-notifications)
  - [ ] [Basic Inventory Tracking](#basic-inventory-tracking)
  - [ ] [Adding Subscribers to Products](#adding-subscribers-to-products)
  - [ ] [In Stock Email Notifications](#in-stock-email-notifications)
  - [ ] [Extracting a Concern](#extracting-a-concern)
  - [ ] [Unsubscribe Links](#unsubscribe-links)
- [ ] [Adding CSS & JavaScript](#adding-css-javascript)
  - [ ] [Propshaft](#propshaft)
  - [ ] [Import Maps](#import-maps)
  - [ ] [Hotwire](#hotwire)
- [ ] [Testing](#testing)
  - [ ] [Fixtures](#fixtures)
  - [ ] [Testing Emails](#testing-emails)
- [ ] [Consistently Formatted Code with RuboCop](#consistently-formatted-code-with-rubocop)
- [ ] [Security](#security)
- [ ] [Continuous Integration with GitHub Actions](#continuous-integration-with-github-actions)
- [ ] [Deploying to Production](#deploying-to-production)
  - [ ] [Adding a User to Production](#adding-a-user-to-production)
  - [ ] [Background Jobs using Solid Queue](#background-jobs-using-solid-queue)
- [ ] [What's Next?](#what-s-next-questionmark)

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
