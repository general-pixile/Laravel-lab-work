# Image Upload with Asynchronous Job Processing

A Laravel application that lets users upload images and processes each
upload in the background using Laravel Queues and Jobs.

## Project Overview

This project demonstrates: - Image upload using a Laravel form. - Saving
uploaded images to Laravel's public storage. - Creating a database
record for each uploaded image. - Dispatching a background job to
process the image. - Running a queue worker independently from the web
server.

## Technologies

-   PHP
-   Laravel
-   Blade
-   MySQL
-   Laravel Queue
-   Laravel Filesystem

## Requirements

-   PHP and Composer
-   Laravel-compatible database (for example, MySQL)
-   Node.js and npm, if your Laravel setup uses frontend assets

## Installation

1.  Clone the repository:

    ``` bash
    git clone YOUR_GITHUB_REPOSITORY_URL
    cd YOUR_PROJECT_FOLDER
    ```

2.  Install PHP dependencies:

    ``` bash
    composer install
    ```

3.  Create your environment file:

    ``` bash
    cp .env.example .env
    php artisan key:generate
    ```

4.  Configure your database connection in `.env`:

    ``` env
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=your_database_name
    DB_USERNAME=your_database_username
    DB_PASSWORD=your_database_password
    ```

5.  Configure the queue driver. For a database queue, set:

    ``` env
    QUEUE_CONNECTION=database
    ```

6.  Run database migrations:

    ``` bash
    php artisan migrate
    ```

    If your Laravel version/project does not already include the jobs
    table migration, create it before migrating:

    ``` bash
    php artisan make:queue-table
    php artisan migrate
    ```

7.  Create the public storage link:

    ``` bash
    php artisan storage:link
    ```

## Main Artisan Commands

Generate the model and migration:

``` bash
php artisan make:model ImageUpload -m
```

Generate the controller:

``` bash
php artisan make:controller ImageUploadController
```

Generate the processing job:

``` bash
php artisan make:job ProcessImageJob
```

Check migration status:

``` bash
php artisan migrate:status
```

## Run the Application

Open two terminals in the project directory.

**Terminal 1 --- Start the Laravel development server:**

``` bash
php artisan serve
```

**Terminal 2 --- Start the queue worker:**

``` bash
php artisan queue:work
```

Open the local URL shown by `php artisan serve` in your browser.

## Important Project Files

  --------------------------------------------------------------------------------------
  File                                               Responsibility
  -------------------------------------------------- -----------------------------------
  `app/Models/ImageUpload.php`                       Image upload model

  `app/Http/Controllers/ImageUploadController.php`   Handles upload requests

  `app/Jobs/ProcessImageJob.php`                     Performs background image
                                                     processing

  `resources/views/uploads/index.blade.php`          Upload form and image listing

  `routes/web.php`                                   Application routes

  `database/migrations/`                             Database table definitions
  --------------------------------------------------------------------------------------

## How It Works

1.  The user selects and submits an image.
2.  Laravel validates the upload and saves the file.
3.  The application creates an image record in the database.
4.  The controller dispatches `ProcessImageJob` to the queue.
5.  The queue worker picks up and executes the job.
6.  The job updates the image record or performs the processing
    implemented in the project.

## Notes

-   Ensure the `public` disk is used if uploaded images should be
    accessible through the public storage link.
-   Keep the queue worker running while testing background processing.
-   The exact processing operation (such as resizing, compression, or
    thumbnail generation) depends on the implementation in
    `ProcessImageJob`.
-   Do not commit `.env`, passwords, API keys, or other secrets to
    GitHub. Commit `.env.example` instead.
-   Do not commit the `vendor/` or `node_modules/` directories.

## GitHub Submission

After testing the application, run:

``` bash
git add .
git commit -m "Add image upload with asynchronous job processing"
git push origin main
```

Replace `main` with your repository's branch name if it is different.

## Author

Student Project --- Laravel Image Upload with Asynchronous Job
Processing
