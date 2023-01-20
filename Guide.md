# School Monitoring

## Table of Contents

- [About](#about)
- [Features](#features)
- [Requirements](#requirements)
- [Project Usage](#project-usage)
  - [Installation](#installation)
  - [Configuration](#configuration)
    - [NPM Scripts](#npm-scripts)
    - [CLI](#cli)
  - [Run](#run)
  - [Test](#test)
- [License](#license)

## About

School Monitoring

## Features

- [x] Administrator

## Requirements

- OS
  - Ubuntu 20 or greater
- Database
  - PostgreSQL 14
- Tools
  - git
  - composer
  - nvm
  - nodejs 18.13.0

## Project Usage

Usage will consist of several parts.

### Instalation

1.  Clone the repository.

        git clone https://github.com/AnasMubarakYasin/school-monitoring.git

2.  Install dependencies.

        npm install
        composer install

### Configuration

You can configure application by npm scripts or cli.

For development purposes, you can skip build step.

#### NPM Scripts

1.  Set environment

    Development

         npm run env

    Production

         npm run env -- --production

2.  Generate Key

    Authentication Key

        npm run key-pair

    Vapid Key

        -

3.  Buid views

    Client

         npm run build:client

    Admin

         npm run build:admin

4.  Build

        npm run build

> Some steps can't use npm scripts, use cli instead.

#### CLI

The CLI using repl sistem system

    npm run console

1.  Set environment

    Development

         env setup

    Production

         env setup @prod

2.  Generate Key

    Authentication Key

        generate auth-key

    Vapid Key

        generate vapid-key

3.  Buid

    Client

        build client

    Admin

        build admin

    Server

        build

4. Push DB to Schema ORM

        db push

> Don't forget to create a database and sync to the environment.

### Run

To run applications for development purposes.

    npm run dev

For deployment environment

    npm start

Without log

    npm start -- --log=false

With pm2

    npx pm2 start build/server.js

### Test

    npm run test

## License

Code and Contributions have [MIT License](https://github.com/adaikan/adaikan/blob/main/LICENSE).

---

**Copyright © 2023  Bladerlaiga, All Right Reserved.**