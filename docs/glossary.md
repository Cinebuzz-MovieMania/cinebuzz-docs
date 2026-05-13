# Glossary

| Term | Meaning |
|------|---------|
| **City** | Top-level location grouping (e.g. Delhi). Contains theatres. |
| **Theatre** | A physical cinema in a city. Contains screens. |
| **Screen** | A specific auditorium in a theatre. Has fixed seats. |
| **Seat** | Permanent layout of a screen — row, column, type, price tier. |
| **Showtime** | A scheduled show: a screen + a movie + a start time. |
| **ShowtimeSeat** | Per-show seat state. One row per `(showtime, seat)`. Status: `AVAILABLE`, `HELD`, `BOOKED`. |
| **Hold** | Temporary lock placed on `ShowtimeSeat` rows during checkout. Expires via `SeatHoldExpiryService`. |
| **Booking** | Final reservation written when a hold is confirmed. |
| **Movie** | Title with metadata (runtime, language, certificate, poster). |
| **Person** | Cast or crew member. Joined to movies via `MoviePerson`. |
| **MoviePerson** | Join entity tying a `Movie` to a `Person` with a `MoviePersonRole` (actor / director / …). |
| **OTP** | One-time password sent over email for registration / password reset. Stored in Redis with TTL. |
| **JWT** | JSON Web Token issued at login; included as `Authorization: Bearer …` on every authenticated request. |
| **`ROLE_USER`** | Default role for self-registered users. |
| **`ROLE_ADMIN`** | Promoted user with admin write access. |
| **`ROLE_SUPER_ADMIN`** | Seeded owner. Can promote/demote admins. |
| **`/cinebuzz`** | Backend context path. Every API URL starts with this. |
| **R2** | Cloudflare's S3-compatible object storage. Used for movie posters. |
| **EC2** | The single Ubuntu virtual machine that hosts Nginx + JAR + SPA + Redis. |
| **Hard refresh** | `Cmd+Shift+R` / `Ctrl+Shift+R` — bypasses browser cache. Required after a frontend deploy. |
