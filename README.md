# Task Management Application

A simple and elegant Laravel web application for managing tasks with drag-and-drop reordering and project filtering.

## Features

- **Create Tasks**: Add new tasks with name and optional project assignment
- **Edit Tasks**: Update task names and project assignments
- **Delete Tasks**: Remove tasks you no longer need
- **Drag & Drop Reordering**: Simply drag tasks to reorder them - priority updates automatically (#1 at top, #2 next, etc.)
- **Project Filtering**: Filter tasks by project using the dropdown selector
- **Beautiful UI**: Modern, responsive design with gradient colors and smooth animations

## Technology Stack

- **Framework**: Laravel 12.x
- **Database**: SQLite (easily switchable to MySQL/PostgreSQL)
- **Frontend**: Blade templates with vanilla JavaScript
- **Drag & Drop**: SortableJS library
- **Styling**: Custom CSS with responsive design

## Database Schema

### Projects Table
- `id` - Primary key
- `name` - Project name
- `created_at` - Timestamp
- `updated_at` - Timestamp

### Tasks Table
- `id` - Primary key
- `name` - Task name
- `priority` - Integer (determines display order)
- `project_id` - Foreign key to projects (nullable)
- `created_at` - Timestamp
- `updated_at` - Timestamp

## Setup Instructions

### Prerequisites
- PHP 8.2 or higher
- Composer
- SQLite (or MySQL/PostgreSQL)

### Installation Steps

1. **Clone or Download the Repository**
   ```bash
   cd /path/to/project
   ```

2. **Install Composer Dependencies**
   ```bash
   php composer.phar install
   # or if Composer is installed globally:
   composer install
   ```

3. **Configure Environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Set Up Database**
   
   The application is configured to use SQLite by default. The database file is already created at `database/database.sqlite`.
   
   If you want to use MySQL instead:
   - Update `.env` file:
     ```
     DB_CONNECTION=mysql
     DB_HOST=127.0.0.1
     DB_PORT=3306
     DB_DATABASE=your_database_name
     DB_USERNAME=your_username
     DB_PASSWORD=your_password
     ```

5. **Run Migrations**
   ```bash
   php artisan migrate
   ```

6. **Seed Sample Projects (Optional)**
   ```bash
   php artisan db:seed --class=ProjectSeeder
   ```
   This creates three sample projects: Personal, Work, and Home.

7. **Start the Development Server**
   ```bash
   php artisan serve --host=0.0.0.0 --port=5000
   ```
   
   The application will be available at `http://localhost:5000`

## Usage Guide

### Adding a Task
1. Fill in the "Task Name" field
2. Optionally select a project from the dropdown
3. Click "Add Task"
4. The task appears at the bottom with the highest priority number

### Editing a Task
1. Click the "Edit" button on any task
2. Update the task name or project
3. Click "Save" to confirm or "Cancel" to discard changes

### Deleting a Task
1. Click the "Delete" button on any task
2. Confirm the deletion in the popup dialog

### Reordering Tasks
1. Click and hold on any task
2. Drag it to the desired position
3. Release to drop
4. Priorities update automatically - the top task becomes #1, second becomes #2, etc.
5. The page refreshes to show updated priorities

### Filtering by Project
1. Use the "Filter by Project" dropdown at the top
2. Select a project to view only its tasks
3. Select "All Projects" to view all tasks

## Deployment Instructions

### Option 1: Traditional Web Server (Apache/Nginx)

1. **Point Document Root** to the `public` directory
2. **Set File Permissions**
   ```bash
   chmod -R 775 storage bootstrap/cache
   ```
3. **Configure .env** for production:
   ```
   APP_ENV=production
   APP_DEBUG=false
   ```
4. **Optimize for Production**
   ```bash
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```

### Option 2: Replit Deployment

1. The application is already configured for Replit
2. Click the "Deploy" button in Replit
3. The workflow is configured to run on port 5000

### Option 3: Docker

1. Create a `Dockerfile` in the project root:
   ```dockerfile
   FROM php:8.2-apache
   
   RUN apt-get update && apt-get install -y \
       git \
       curl \
       zip \
       unzip
   
   RUN docker-php-ext-install pdo pdo_mysql
   
   COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
   
   WORKDIR /var/www/html
   COPY . .
   
   RUN composer install --no-dev --optimize-autoloader
   RUN php artisan config:cache
   
   RUN chown -R www-data:www-data storage bootstrap/cache
   
   EXPOSE 5000
   CMD php artisan serve --host=0.0.0.0 --port=5000
   ```

2. Build and run:
   ```bash
   docker build -t task-manager .
   docker run -p 5000:5000 task-manager
   ```

## Code Structure

```
app/
├── Http/Controllers/
│   └── TaskController.php     # Handles all task operations
├── Models/
    ├── Task.php               # Task model with relationships
    └── Project.php            # Project model with relationships

database/
├── migrations/
│   ├── *_create_projects_table.php
│   └── *_create_tasks_table.php
└── seeders/
    └── ProjectSeeder.php      # Sample project data

resources/views/tasks/
└── index.blade.php            # Main task management interface

routes/
└── web.php                    # Application routes
```

## Laravel Best Practices Used

- **Eloquent ORM**: Used for all database operations with proper relationships
- **Resource Controllers**: RESTful controller structure
- **Route Model Binding**: Automatic model injection in controller methods
- **Blade Templates**: Using Laravel's templating engine
- **Form Validation**: Server-side validation using `$request->validate()`
- **CSRF Protection**: All forms include CSRF tokens
- **Mass Assignment Protection**: Models use `$fillable` properties
- **Database Migrations**: Version-controlled database schema
- **Seeders**: Repeatable sample data insertion

## Troubleshooting

### Port Already in Use
If port 5000 is occupied, change the port in the serve command:
```bash
php artisan serve --host=0.0.0.0 --port=8000
```

### Database Locked (SQLite)
SQLite may lock under heavy concurrent use. Consider switching to MySQL:
1. Update `.env` with MySQL credentials
2. Run `php artisan migrate:fresh`

### Permission Denied Errors
Ensure web server has write access:
```bash
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

### Drag & Drop Not Working
- Ensure JavaScript is enabled in your browser
- Check browser console for errors
- Verify SortableJS CDN is accessible

## License

This is a demonstration project created for evaluation purposes.

## Credits

- Laravel Framework: https://laravel.com
- SortableJS: https://sortablejs.github.io/Sortable/
