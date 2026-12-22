---
applyTo: "src/**/*.py"
---
## Backend Guidelines
- Define feature API endpoints in the `routers` folder; keep application-level routes such as the root redirect in `src/app.py`.
- Load example database content from the `database.py` file.
- Log sensitive error details on the server, and return safe, structured error responses to the frontend.
- Ensure all APIs are explained in the documentation.
- Verify changes in the backend are reflected in the frontend (`src/static/**`). If possible breaking changes are found, mention them to the developer.
