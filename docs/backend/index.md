# Backend

Spring Boot REST API.

- **Java 21**, Spring Boot 3.4.5
- MySQL (JPA), Redis (OTP / reset codes), Cloudflare R2 (posters), SMTP (mail)
- JWT auth, three roles
- Exposed under context path `/cinebuzz`, port 8010

## Repo

[Cinebuzz-MovieMania / cinebuzz-backend](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend)

## Repo-level docs

The detailed local-setup / package-layout / conventions lives in the backend repo:

- [`README.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/README.md)
- [`local-setup.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/local-setup.md)
- [`architecture.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/architecture.md)
- [`api.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/api.md)
- [`auth.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/auth.md)
- [`domain-model.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/domain-model.md)
- [`conventions.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/conventions.md)

## On this site

Only cross-cutting topics:

- [API reference](api-reference.md)
- [Notable flows](notable-flows.md)
