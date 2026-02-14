# Python Backend

This is a desktop application built in Python for managing projects, tasks, employees, and messages using a graphical user interface powered by Tkinter.

## 🚀 Features

- **User accounts:** Register and log in with unique usernames.
- **Employee management:** Add and assign employees to projects.
- **Project CRUD:** Create, read, update, and delete projects with client info, time estimations, and due dates.
- **Task management:** Create tasks, assign them to employees, set statuses and priorities.
- **Project messages:** Leave notes or messages within a project scope.
- **Boards & views:** Visual boards for projects and tasks, including project and task detail views.
- **Validation & persistence:** Input validation and JSON-based data persistence (`db/` directory).

## 📁 Project Structure

```
main.py              # entry point of the application
controller/          # controllers that connect views with services
dao/                 # data access objects for JSON repositories
entity/              # domain models (Employee, Project, Task, etc.)
exceptions/          # custom exception classes
helpers/             # utilities (ID generation, JSON helpers)
validators/          # input validation logic
services/            # business logic and application rules
view/                # Tkinter-based GUI views
static/              # static assets used by views (images, styles)
db/                  # JSON files storing application data
```

## 🛠️ Requirements

- Python 3.8 or newer
- Tkinter (usually included with standard Python installations)

No external dependencies are required beyond the Python standard library.

## 💡 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/Python-Backend.git
   cd Python-Backend
   ```

2. **Run the application**
   ```bash
   python main.py
   ```

3. **Use the GUI**
   - Register a new account or log in with an existing username.
   - Create projects, tasks, and assign employees.
   - Navigate through boards, messages, and edit details via provided views.

4. **Data persistence**
   - All data is stored as JSON files in the `db/` directory.
   - The application automatically loads and saves changes as you interact with it.

## 🧩 Extending the Application

The codebase follows a clean MVC-style separation:

- **Data layer (DAO)** uses repository patterns for JSON storage
- **Service layer** contains business rules and validation
- **Controller layer** mediates between GUI and services
- **View layer** handles user interaction and display via Tkinter

You can easily add new features (e.g., new entities or views) by following these patterns.

## 📄 Documentation

Additional design documents are available in the `docs/` folder, including a project summary and entity diagrams.

## 🔧 Development Notes

- `helpers/id_generator_uuid.py` generates unique identifiers for entities.
- Validators ensure data consistency (lengths, date formats, assignment rules).
- JSON repositories (`dao/json_repository.py`) abstract file operations.

## 📝 License

This project is licensed under [LICENSE.md](LICENSE.md).

---

Feel free to explore, modify, or contribute to this project!
