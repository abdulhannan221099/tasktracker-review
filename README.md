# TaskTracker

A C# coursework project that grows from a JSON-backed console app into an authenticated ASP.NET Core API. Users organize their own tasks by category, priority, due date, and completion status.

**.NET 10 · ASP.NET Core · EF Core · SQLite**

[Download the Visual Studio projects](./TaskTracker-Review.zip?raw=true) · [See the change log](./CHANGES.txt) · [Download the Git bundle](./tasktracker.bundle?raw=true)

## Run the final API

Install the .NET 10 SDK and extract the ZIP. Open a terminal in the folder containing `TaskTracker.sln`, or open the solution in desktop Visual Studio with .NET 10 support.

```powershell
dotnet build TaskTracker.sln -m:1
cd Milestone05_WebAPI
dotnet run
```

Open [Swagger on localhost](http://localhost:5055/swagger) to see the routes and request shapes. The app applies its EF Core migration on startup and creates a local SQLite database. SQL Server is not needed for this version.

## Try the API

Swagger can show the routes and exercise registration and login. This build does **not** configure bearer-token entry in Swagger UI. Open a second PowerShell window for authenticated requests. This example creates a disposable account, looks up the Study category, creates a task, and retrieves it by ID:

```powershell
$base = 'http://localhost:5055'
$user = @{ username = "demo-$(Get-Random)"; password = 'LocalDemo945!' } | ConvertTo-Json
$null = Invoke-RestMethod "$base/api/auth/register" -Method Post -ContentType 'application/json' -Body $user
$session = Invoke-RestMethod "$base/api/auth/login" -Method Post -ContentType 'application/json' -Body $user
$headers = @{ Authorization = "Bearer $($session.accessToken)" }

$study = Invoke-RestMethod "$base/api/categories" -Headers $headers |
  Where-Object { $_.name -eq 'Study' }
$body = @{
  title = 'Review the database relationships'
  categoryId = $study.id
  priority = 'High'
  completed = $false
} | ConvertTo-Json

$task = Invoke-RestMethod "$base/api/tasks" -Method Post -Headers $headers -ContentType 'application/json' -Body $body
Invoke-RestMethod "$base/api/tasks/$($task.id)" -Headers $headers
```

The README inside the ZIP has the full walkthrough for updating, deleting, testing invalid input, and checking that a second account cannot read another user's task. Use synthetic data; this is a local example, not a hosted API.

## Five milestones

Each milestone is a separate project inside the ZIP. Run one by opening a terminal in its folder and using `dotnet run`. The milestones use separate local data stores.

| Stage | What changed | What to try |
| --- | --- | --- |
| 01 · Basic Console | A console menu stores task titles in JSON. | Add and find a task, then restart to see it persist. |
| 02 · OOP Console | A task class adds stable IDs and manages completion. | Complete a task, then reopen the app. |
| 03 · Layered Console | The menu, service, and file storage are separated. Accounts get their own task lists. | Create two accounts and compare their lists. |
| 04 · Database | EF Core migrations replace JSON with relational tables. | Inspect the user, category, and task relationships; run `queries.sql`. |
| 05 · Web API | Controllers and request validation replace the menu. ASP.NET Core Identity handles sign-in. | Create a task and verify that another account cannot read it. |

## How a task is saved

`POST /api/tasks` → `TasksController` → `TaskService` → `TaskRepository` → EF Core → SQLite

The controller gets the owner ID from the authenticated account, not the request body. The service validates the title, priority, and category. The repository saves the task and filters reads by owner. A task has foreign keys to both its owner and its category. The API supports GET, POST, PUT, and DELETE.

## Verification

A fresh .NET 10 build on Linux passed with zero warnings and errors. The runnable checks passed for all five milestones, including persistence, migrations, joins and aggregates, sign-in, ownership, CRUD, and expected status codes. Windows Visual Studio and SQL Server were not tested.

After building, run `python Checks/verify_project.py` from the extracted solution folder to repeat the checks with disposable data.

## Source and history

The main branch holds the review documentation and downloads. The source projects are in the ZIP; their eight review commits are in the Git bundle, not this repository’s Commits tab.

```powershell
git clone -b main ./tasktracker.bundle TaskTracker
cd TaskTracker
git log --reverse --oneline
```

This coursework contains AI-assisted reconstruction and review revisions. The bundle records the imported baseline and those revisions; it does not establish when the original semester milestones were completed. The [instructor’s BackendCourse examples](https://github.com/ArturCodeAcademy/BackendCourse) were used as a reference.
