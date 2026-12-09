# AI disclosure

I acknowledge the use of Claude Code (https://claude.com/claude-code) for checkpoint 4 (labs 10 and 11). Claude Code wrote the code of both labs: the web page in frontend/ with its three TODOs, CORS in the API and its tests, settings.py, the Dockerfile, compose.yaml, .env.example and the Docker section of the README. It ran the tests and the app to check them, and opened and merged the pull requests after I asked it to. The prompts I used include "do it yourself", "push", "Do everything!" and "did you review everything before upload?". I then went through the result so that I can explain it, below.

What I checked and can explain:

Why API_BASE lives only in config.js
The page has to know where the API is, and I keep that address in one place: frontend/config.js, which says http://localhost:8000/api. index.html loads config.js first. Then app.js builds every request as API_BASE + path. If the API moves, for example to Azure, I change one line and every call follows. If the address were copied into each fetch, I would have to find and fix every copy, and missing one would break that request.

Why the Dockerfile installs dependencies before copying the code
Docker builds the image in layers and reuses a layer if nothing it depends on has changed. So the Dockerfile first copies only pyproject.toml and uv.lock and runs uv sync --no-install-project. That layer only rebuilds when the dependencies change. The code in src/ is copied after it, because the code changes much more often. When I edit the code, Docker reuses the installed packages and only redoes the last steps, which makes rebuilds fast. If the code came first, every small edit would reinstall all the packages.

Why api waits until db is healthy
When the API starts, it connects to PostgreSQL and creates the tables. A plain depends_on only waits for the db container to start, and Postgres needs a few seconds before it accepts connections. So the API could start too early and crash. In compose.yaml, db has a healthcheck that runs pg_isready every 2 seconds, up to 15 times. With condition: service_healthy, Compose starts api only once that check passes, so the database is ready when the API connects.
