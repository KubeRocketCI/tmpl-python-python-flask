# tmpl-python-flask

KubeRocketCI template for a Python web service built with Flask.

It is a minimal app with one route, `GET /`, a pytest test, flake8 and pylint.

## Stack

| Component     | Version                                      |
| ------------- | -------------------------------------------- |
| Python        | 3.13 (`requires-python` in `pyproject.toml`) |
| Flask         | 3.1                                          |
| Tests         | pytest                                       |
| Lint          | flake8 and pylint, line length 120           |
| Runtime image | `python:3.13-slim`, runs as a non-root user  |

Dependencies are pinned in `pyproject.toml`. `requirements.txt` repeats them for the Docker build, so change both together.

## Develop

```bash
pip install -r requirements.txt
flask --app app run --port 8080      # http://localhost:8080
python -m flake8 --max-line-length 120 .
python -m pylint app.py tests
python -m pytest
```

## Docker

```bash
docker build -t tmpl-python-flask .
docker run --rm -p 8080:8080 tmpl-python-flask
```

The image starts the Flask development server. Put a production WSGI server such as gunicorn in front of it for real workloads.

## License

Apache License 2.0, see [LICENSE](LICENSE).
