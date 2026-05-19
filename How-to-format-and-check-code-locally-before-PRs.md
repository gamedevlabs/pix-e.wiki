# Backend CI Tests
run these commands in /backend in your python (virtual) environment:

- formatting: ``black .``
- sorted imports: ``isort .``
- linting: ``flake8 .``
- static type checking: ``mypy .``

# Frontend CI Tests
run these commands in /frontend:

- formatting: ``npm run format`` & ``npm run format-check``
- linting: ``npm run lint``
- build ``npm run build``