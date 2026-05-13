# Routing & roles

Frontend route protection mirrors the backend role rules. The backend is authoritative — the frontend check is for UX only.

## Roles (`AuthContext`)

| Role string in `localStorage.cinebuzz_user.role` | Helpers |
|--------------------------------------------------|---------|
| `ROLE_USER` | `isAdmin() === false`, `isSuperAdmin() === false` |
| `ROLE_ADMIN` | `isAdmin() === true`, `isSuperAdmin() === false` |
| `ROLE_SUPER_ADMIN` | `isAdmin() === true`, `isSuperAdmin() === true` |

## ProtectedRoute behavior

| Prop | Effect |
|------|--------|
| (no flag) | Requires any logged-in user. |
| `adminOnly` | Requires `isAdmin()` (admin or super admin). |
| `superAdminOnly` | Requires `isSuperAdmin()`. |

Unauthorized users are redirected to `/login`.

## Full route table

See [`cinebuzz-frontend/docs/routing.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-frontend/blob/main/docs/routing.md).
