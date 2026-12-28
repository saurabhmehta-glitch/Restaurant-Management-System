# Contributing

Thanks for your interest in improving the Restaurant Table Reservation & Menu Management System.

## Before making a change

1. Check existing issues or open a discussion describing the change.
2. Keep changes focused and consistent with the current Angular / Spring Boot architecture.
3. Do not commit credentials, local environment files, build output or dependency folders.

## Development workflow

1. Fork the repository and create a feature branch.
2. Make the change and add or update tests where practical.
3. Run the relevant checks:
   - Backend: `./mvnw test` from `backend/restaurant-springboot`.
   - Frontend: `npm test` and `npm run build` from `frontend/restaurant-angular`.
4. Update the README or API collection if behavior or setup instructions change.
5. Open a pull request describing the motivation, implementation and verification performed.

## Pull request checklist

- [ ] The change has a clear purpose and scope.
- [ ] Existing behavior is preserved unless the change intentionally updates it.
- [ ] Tests were added or updated where appropriate.
- [ ] Relevant tests/build checks were run, and results are reported accurately.
- [ ] Documentation is updated where needed.
- [ ] No secrets, personal data, generated files or unrelated changes are included.
