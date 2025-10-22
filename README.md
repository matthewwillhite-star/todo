# Todo App

A simple and efficient todo application for managing your daily tasks and staying organized.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-active-brightgreen)

## Table of Contents

- [Description](#description)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Examples](#examples)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

## Description

Todo App is a task management application designed to help you organize your work and personal tasks efficiently.
Whether you're managing a simple daily checklist or tracking complex projects, this application provides the tools you need to stay productive and organized.

The app allows you to create, read, update, and delete tasks with ease, while offering advanced features like priority levels, due dates, filtering, and search capabilities to help you focus on what matters most.

### Why Use This Todo App?

- **Simple and Intuitive**: Clean interface that gets out of your way
- **Flexible Organization**: Use tags, priorities, and categories to organize tasks your way
- **Fast and Efficient**: Quickly add and manage tasks without unnecessary complexity
- **Persistent Storage**: Your tasks are safely stored and available whenever you need them

## Features

- ✅ **Task Management**
  - Create new tasks with titles and descriptions
  - Edit existing tasks
  - Delete tasks you no longer need
  - Mark tasks as complete or incomplete

- 🎯 **Priority Levels**
  - Set task priorities (High, Medium, Low)
  - Visual indicators for priority levels
  - Filter and sort by priority

- 📅 **Due Dates**
  - Assign due dates to tasks
  - Track upcoming deadlines
  - View overdue tasks

- 🏷️ **Categories and Tags**
  - Organize tasks with custom categories
  - Add multiple tags to tasks
  - Filter by category or tag

- 🔍 **Search and Filter**
  - Search tasks by keyword
  - Filter by status, priority, or due date
  - Sort tasks by various criteria

- 💾 **Data Persistence**
  - Automatic saving of all tasks
  - Import and export functionality
  - Backup and restore capabilities

## Installation

### Prerequisites

Before installing the Todo App, ensure you have the following installed:

- Node.js 14.0 or higher
- npm 6.0 or higher (comes with Node.js)
- Git

### Quick Install

#### Option 1: Install via npm (if published)

```bash
npm install -g todo-app
```

#### Option 2: Install from Source

1. Clone the repository:

```bash
git clone https://github.com/yourusername/todo-app.git
cd todo-app
```

2. Install dependencies:

```bash
npm install
```

3. Build the application (if required):

```bash
npm run build
```

4. Link for global usage (optional):

```bash
npm link
```

#### Option 3: Using Docker

If you prefer to use Docker:

```bash
docker pull yourusername/todo-app
docker run -p 3000:3000 yourusername/todo-app
```

Or with docker-compose:

```bash
docker-compose up
```

### Verification

Verify the installation by running:

```bash
todo --version
```

You should see the version number displayed.

## Usage

### Getting Started

Once installed, you can start using the Todo App immediately.

#### Adding Your First Task

```bash
todo add "Buy groceries"
```

#### Viewing Your Tasks

```bash
todo list
```

### Basic Commands

#### Create a New Task

Add a simple task:

```bash
todo add "Task description"
```

Add a task with priority:

```bash
todo add "Important meeting" --priority high
```

Add a task with due date:

```bash
todo add "Submit report" --due 2024-12-31
```

Add a task with tags:

```bash
todo add "Review code" --tags work,development
```

#### List Tasks

List all tasks:

```bash
todo list
```

List only pending tasks:

```bash
todo list --status pending
```

List high-priority tasks:

```bash
todo list --priority high
```

List tasks due today:

```bash
todo list --due today
```

#### Complete a Task

Mark a task as complete by its ID:

```bash
todo complete 1
```

Or use the shorthand:

```bash
todo done 1
```

#### Edit a Task

Update task title:

```bash
todo edit 1 --title "Updated task title"
```

Change task priority:

```bash
todo edit 1 --priority low
```

Update due date:

```bash
todo edit 1 --due 2024-12-25
```

#### Delete a Task

Remove a task by its ID:

```bash
todo delete 1
```

Or use the shorthand:

```bash
todo rm 1
```

#### Search Tasks

Search for tasks containing specific keywords:

```bash
todo search "meeting"
```

#### View Task Details

Show detailed information about a specific task:

```bash
todo show 1
```

### Advanced Usage

#### Filtering and Sorting

Combine multiple filters:

```bash
todo list --status pending --priority high --sort due-date
```

#### Bulk Operations

Complete multiple tasks:

```bash
todo complete 1 2 3
```

Delete multiple tasks:

```bash
todo delete 1 2 3
```

#### Task Categories

Create a task with a category:

```bash
todo add "Design mockups" --category "Work Projects"
```

List tasks by category:

```bash
todo list --category "Work Projects"
```

#### Export and Import

Export tasks to a file:

```bash
todo export --output tasks.json
```

Import tasks from a file:

```bash
todo import --input tasks.json
```

## Examples

### Example 1: Daily Task Management

```bash
# Add morning tasks
todo add "Morning standup meeting" --due today --priority high
todo add "Review pull requests" --due today --tags work,code-review
todo add "Update documentation" --due today --priority medium

# List today's tasks
todo list --due today

# Complete tasks as you go
todo done 1
todo done 2

# Check what's remaining
todo list --status pending
```

### Example 2: Project Planning

```bash
# Create project tasks
todo add "Define project requirements" --category "New Project" --priority high
todo add "Create wireframes" --category "New Project" --priority medium
todo add "Set up development environment" --category "New Project" --priority medium
todo add "Initial database schema" --category "New Project" --priority low

# View all project tasks
todo list --category "New Project"

# Sort by priority
todo list --category "New Project" --sort priority
```

### Example 3: Weekly Review

```bash
# View all completed tasks this week
todo list --status completed --date-range "this week"

# View pending high-priority tasks
todo list --status pending --priority high

# Search for specific topics
todo search "meeting"

# Export for backup
todo export --output backup-$(date +%Y%m%d).json
```

## Configuration

### Configuration File

The Todo App uses a configuration file located at:

- **Linux/Mac**: `~/.config/todo-app/config.json`
- **Windows**: `%APPDATA%\todo-app\config.json`

### Configuration Options

```json
{
  "storage": {
    "type": "json",
    "path": "~/.local/share/todo-app/tasks.json"
  },
  "display": {
    "dateFormat": "YYYY-MM-DD",
    "colorEnabled": true,
    "maxTasksPerPage": 20
  },
  "defaults": {
    "priority": "medium",
    "sortBy": "created",
    "sortOrder": "desc"
  },
  "notifications": {
    "enabled": true,
    "dueDateReminder": true,
    "reminderDays": 1
  }
}
```

### Environment Variables

You can also configure the app using environment variables:

```bash
export TODO_DATA_PATH="/path/to/tasks.json"
export TODO_DATE_FORMAT="MM/DD/YYYY"
export TODO_COLOR_ENABLED="true"
```

## Contributing

We welcome contributions to the Todo App! Here's how you can help:

### Reporting Issues

If you find a bug or have a feature request:

1. Check if the issue already exists in the [Issues](https://github.com/yourusername/todo-app/issues) section
2. If not, create a new issue with a clear title and description
3. Include steps to reproduce (for bugs) or use cases (for features)

### Submitting Changes

1. Fork the repository
2. Create a new branch for your feature or bugfix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes and commit with clear messages:
   ```bash
   git commit -m "Add feature: description of feature"
   ```
4. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Create a Pull Request with a clear description of your changes

### Development Setup

```bash
# Clone your fork
git clone https://github.com/yourusername/todo-app.git
cd todo-app

# Install dependencies
npm install

# Run tests
npm test

# Run in development mode
npm run dev

# Build for production
npm run build
```

### Code Style

- Follow the existing code style
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

```
Copyright (c) 2024 Todo App Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

## Support

If you need help or have questions:

- 📧 Email: support@todoapp.example.com
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/todo-app/discussions)
- 🐛 Bug Reports: [GitHub Issues](https://github.com/yourusername/todo-app/issues)
- 📖 Documentation: [Full Documentation](https://docs.todoapp.example.com)

## Acknowledgments

- Thanks to all contributors who have helped improve this project
- Inspired by productivity tools and task management best practices
- Built with ❤️ by the open-source community

---

**Made with ❤️ for productivity enthusiasts everywhere**
