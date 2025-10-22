# Overview

This is a Laravel-based task management application that enables users to create, edit, delete, and organize tasks through an intuitive drag-and-drop interface. Tasks can be associated with projects and filtered accordingly. The application uses SQLite for data storage and features a modern, responsive UI with custom styling and vanilla JavaScript for interactivity.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Framework & Runtime
- **Framework**: Laravel 12.x (PHP 8.2+)
- **Frontend Stack**: Blade templating engine with vanilla JavaScript for dynamic behavior
- **Build System**: Vite for asset compilation with Tailwind CSS 4.0

The application follows Laravel's MVC architecture pattern, leveraging the framework's built-in features for routing, database interactions, and view rendering.

## Database Architecture
- **Database**: SQLite (default), with easy migration path to MySQL/PostgreSQL
- **Schema Design**: Two primary entities with a one-to-many relationship
  - **Projects**: Simple table storing project names with timestamps
  - **Tasks**: Core entity with name, priority (for ordering), optional project association via foreign key, and timestamps
  
The priority field enables user-controlled ordering through drag-and-drop, with lower numbers appearing first in the list.

## Frontend Architecture
- **Template Engine**: Laravel Blade for server-side rendering
- **Styling**: Tailwind CSS 4.0 via Vite plugin, with custom CSS for gradients and animations
- **Interactivity**: Vanilla JavaScript with SortableJS library for drag-and-drop functionality
- **State Management**: Simple client-side JavaScript without a framework, AJAX calls for server updates
- **Asset Pipeline**: Vite handles CSS and JavaScript bundling with hot module replacement in development

The UI implements responsive design principles and provides immediate visual feedback for user actions.

## Application Logic
- **Drag-and-Drop Reordering**: SortableJS handles the drag-and-drop UI, with JavaScript sending position updates to the server via AJAX. The server recalculates priority values to maintain consistent ordering.
- **Project Filtering**: Client-side filtering using a dropdown selector that shows/hides tasks based on project assignment
- **CRUD Operations**: Standard Laravel controllers handle Create, Read, Update, and Delete operations for both tasks and projects

## Development Workflow
- **Package Management**: Composer for PHP dependencies, npm for JavaScript dependencies
- **Development Scripts**: Composer scripts automate setup (install, env copy, key generation, migrations, asset building) and provide a concurrent development server with queue worker, log viewer (Pail), and Vite dev server
- **Code Quality**: Laravel Pint for code formatting following Laravel conventions

# External Dependencies

## Core Framework Dependencies
- **laravel/framework (^12.0)**: Main framework providing routing, database, templating, and all core functionality
- **laravel/tinker (^2.10.1)**: REPL for interactive debugging and testing

## HTTP & Networking
- **guzzlehttp/guzzle (^7.8)**: HTTP client for potential external API integrations
- **fruitcake/php-cors (^1.3)**: CORS middleware for cross-origin request handling

## Frontend Build Tools
- **vite (^7.0)**: Modern frontend build tool and dev server
- **@tailwindcss/vite (^4.0)**: Tailwind CSS integration for Vite
- **laravel-vite-plugin (^2.0)**: Laravel-specific Vite configuration
- **axios (^1.11)**: HTTP client for AJAX requests from the browser

## Development Tools
- **laravel/sail (^1.41)**: Docker-based local development environment
- **laravel/pail (^1.2.2)**: Real-time log viewer for development
- **laravel/pint (^1.24)**: PHP code style fixer
- **phpunit/phpunit (^11.5)**: Testing framework
- **fakerphp/faker (^1.23)**: Test data generation
- **mockery/mockery (^1.6)**: Mocking framework for tests

## Utility Libraries
- **dragonmantank/cron-expression (^3.4)**: CRON expression parsing for scheduled tasks
- **nesbot/carbon**: Date/time manipulation (included via Laravel framework)
- **symfony/* packages**: Various Symfony components used by Laravel core

## Client-Side Libraries
- **SortableJS**: Drag-and-drop library for task reordering (loaded via CDN or bundled, based on implementation)

## Database
- **SQLite**: Default embedded database requiring no external server
- The application architecture allows switching to **MySQL** or **PostgreSQL** by updating database configuration and connection settings