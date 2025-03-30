This guide is for developers or contributors who want to modify or extend FRacker.

---

## Folder Structure

```bash
finance_tracker/
├── app/                 # Flask app modules (models, routes, services)
├── config/              # App and environment configs
├── docker/              # Docker and Nginx related files
├── tests/               # Unit tests
├── .devcontainer/       # VS Code dev container config
├── Dockerfile           # Main Docker build
├── docker-compose.yml   # Docker Compose config
└── requirements.txt     # Python dependencies
```

---

## VS Code Devcontainer Setup

If using [[VS Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers)](https://code.visualstudio.com/docs/devcontainers/containers):

1. Make sure Docker is running.
2. Open the project folder in VS Code.
3. You should see a prompt to "Reopen in Container."
4. If not, open the Command Palette → `Dev Containers: Reopen in Container`

---

## Linting

We use **flake8** to maintain code quality.

To run linting inside the dev container or your local environment:

```bash
flake8 app
```

---

## Running Unit Tests

Tests are located in the `tests/` directory.

To run all tests:

```bash
pytest tests
```

---

## Seeding the Database

You can seed the database with default data using the included CLI command:

```bash
docker compose exec web flask seed_db
```

This creates default users, categories, and any other initial setup data.

---

## Adding New Features

Follow the modular pattern:
- Put reusable logic in `services/`
- Put route handlers in `routes/`
- Add new models to `models/`

Be sure to include:
- Unit tests
- Schema validations (if applicable)

---

## Contributing

Pull requests are welcome! Please open an issue first to discuss major changes.

If you'd like to contribute:
1. Fork the repo
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

Thanks for helping make FRacker better!