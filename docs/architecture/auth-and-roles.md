# Auth and roles

!!! info "Stub"
    A full version lives in [`cinebuzz-backend/docs/auth.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/auth.md). Lift it here when you want a system-level description (frontend + backend together).

## Summary

- **JWT bearer tokens** issued by the backend on login and registration completion.
- **Stateless backend** — no server-side sessions.
- **Three roles**: `ROLE_SUPER_ADMIN`, `ROLE_ADMIN`, `ROLE_USER`.
- **OTP and password-reset codes** stored in Redis with a TTL; the corresponding "request" rows persist in MySQL for audit.
- **URL-level role rules** are enforced in `SecurityConfig.securityFilterChain(...)` on the backend; the frontend's `ProtectedRoute` mirrors them for UX only.
