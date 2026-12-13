# TaskTracker

A personal task organizer built in five runnable stages, from a JSON-backed console app to an authenticated C# Web API. The final API lets each user manage their own tasks with categories, priorities, optional due dates, and completion status.

**C# · .NET 10 · ASP.NET Core · EF Core · SQLite**

[Get the source ZIP](TaskTracker-Review.zip) · [See the change log](CHANGES.txt) · [Get the Git history](tasktracker.bundle)

## Quick start

1. Download **TaskTracker-Review.zip** and select **Extract All** on Windows.
2. In the extracted folder containing `TaskTracker.sln`, use the **.NET 10 SDK** to build and start the final API. If you prefer an IDE, open the solution in desktop Visual Studio with .NET 10 support.

```powershell
dotnet build TaskTracker.sln -m:1
cd Milestone05_WebAPI
dotnet run
```

Open [Swagger on localhost](http://localhost:5055/swagger) once the API is running. The database is created locally. The README inside the ZIP includes a copyable PowerShell demo for registration, login, and task requests.

## Try the API

With the app running locally, follow this sequence in Swagger or use the PowerShell walkthrough in the ZIP:

| Step | Request | What to look for |
| --- | --- | --- |
| Create a demo account and sign in | `POST /api/auth/register`, then `POST /api/auth/login` | A bearer token for the signed-in user |
| Find a category | `GET /api/categories` | An available category ID for your first task |
| Add and list a task | `POST /api/tasks`, then `GET /api/tasks` | The new task appears in your list |
| Edit or complete it | `PUT /api/tasks/{id}` | Updated task details and completion state |
| Try a second account | `GET /api/tasks/{id}` with the second account’s token | The request is denied; the first user’s task data is not returned |

Use synthetic data; this is a local coursework demo, not a hosted service. The current build uses `PUT` for updates; it does not expose a `PATCH` endpoint.

## Five milestones

| Stage | What changed | What to try |
| --- | --- | --- |
| **01 · Basic Console** | A task menu stores titles in JSON. | Add and find a task, then restart to check persistence. |
| **02 · OOP Console** | A task class adds stable IDs and manages completion. | Complete a task, then reopen the app. |
| **03 · Layered Console** | The menu, service, and file storage are separated; users sign in to their own task list. | Create two accounts and compare their lists. |
| **04 · Database** | EF Core migrations replace JSON with a relational SQLite database. | Inspect the user, category, and task relationships; try the included SQL queries. |
| **05 · Web API** | Controllers and request validation replace the console; ASP.NET Core Identity handles sign-in. | Create a task, then check that a second user can’t access it. |

## How the API is organized

```text
HTTP request → Controller → Task service → Repository → EF Core → SQLite
```

The API takes the task owner from the signed-in account, not the request body. Each milestone runs independently and keeps its own local data. The course prefers SQL Server; this review build uses SQLite and does not claim SQL Server compatibility.

## What was verified

- A clean .NET 10 solution build on Linux, with all five milestones exercised.
- EF Core migrations and data persistence after restarting.
- Registration, login, task creation and editing, and access denied for a second user.
- Input validation and expected HTTP responses, including unauthorized, forbidden, and missing-task cases.

To repeat the checks, run `python Checks/verify_project.py` from the extracted solution folder after building. The checks use disposable data. A Windows Visual Studio build was not tested.

## Review the Git history

The eight commits are in the downloadable Git bundle, not this repository’s **Commits** tab. After downloading `tasktracker.bundle`, run:

```powershell
git clone -b main ./tasktracker.bundle TaskTracker
cd TaskTracker
git log --reverse --oneline
```

The bundle records the imported baseline and subsequent AI-assisted review changes, not when the semester milestones were originally completed. See [the instructor’s examples](https://github.com/ArturCodeAcademy/BackendCourse) for the course reference.
