# LegacyCare Desk

A small internal service-request tracker built with ASP.NET Core MVC, C#, MySQL, HTML and CSS.

## Business problem

In many established offices and small manufacturing companies, day-to-day IT, facilities and administration issues are reported through calls, paper notes, email chains or separate spreadsheets. Requests can be missed, ownership is unclear and managers cannot quickly see what is still open.

LegacyCare Desk gives teams one simple place to record a request, assign it, set its priority and update its status. The dashboard provides a quick view of open, in-progress and resolved work.

## Features

- Create, view, edit and delete service requests (CRUD).
- Record department, reporter, assignee, priority and status.
- Search by title, department or reporter.
- Filter requests by status.
- Dashboard counts for total, open, in-progress and resolved requests.
- Server-side validation and parameterized SQL queries.

## Technology

- ASP.NET Core MVC (.NET 10)
- C#
- MySqlConnector (ADO.NET)
- MySQL
- Razor, HTML and CSS

## Run locally

### Requirements
- .NET 10 SDK
- MySQL Server 8.x (or a compatible MySQL server)
- Visual Studio 2022 with the latest supported .NET tooling, or VS Code

### 1. Create the database
Run `database/schema.sql` in MySQL Workbench or the MySQL command line. It creates the database, table and three sample requests.

### 2. Set your database password
Open `appsettings.json` and replace `CHANGE_ME` in `DefaultConnection` with your local MySQL password. For a shared/public deployment, do not commit real credentials. Use environment variables or user secrets instead.

### 3. Start the app
From this folder, run:

```bash
dotnet restore
dotnet run
```

Open the local URL printed in the terminal.

## Suggested test cases

1. Create a request with a title, description, department and reporter.
2. Edit it and change the assignee and status to `In Progress`.
3. Search using part of the title or department.
4. Filter by `Open` and then by `Resolved`.
5. Delete a sample request and confirm it disappears from the list.

## Current scope and next improvements

This is a learning/demo project. It does not yet include login, role permissions, email notifications, file attachments, audit history or production deployment configuration. For a real company rollout, add authentication and authorization, audit logs, backups, HTTPS configuration, secret management and automated tests. A useful next step would be role-based access for employees, support staff and managers.

## Portfolio note

The sample records are fictional. Replace them with your own test data and add screenshots of the dashboard, request form and filtered request list to your GitHub README. Be ready to explain the database table, controller actions, validation and parameterized queries in an interview.
