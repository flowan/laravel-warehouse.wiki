## Installation

You can create a new project using Composer:

```bash
composer create-project flowan/laravel-warehouse
```

You can run the application using the following command:

```bash
sail up -d
```

Or using the built-in PHP server:

```bash
php artisan serve
```

## Create a user

You can create a new user using the following command:

```bash
php artisan make:filament-user
```

## Create a bucket

In order to store files, you need to create a bucket. You can create a new bucket in the admin panel.

## Create a token

You can create a new token in the admin panel.

A token is required to authenticate requests to the storage.

## Configure HTTP adapter

Add https://github.com/flowan/laravel-filesystem-http to your project. Check the [README.md](https://github.com/flowan/laravel-filesystem-http/blob/main/README.md) to configure the adapter.