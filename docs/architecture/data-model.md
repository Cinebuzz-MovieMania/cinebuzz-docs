# Data model

!!! info "Stub"
    This page is a placeholder. The authoritative data-model description currently lives in [`cinebuzz-backend/docs/domain-model.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/domain-model.md). Move the diagram and entity table here once you want a single canonical view.

## Quick map

- `User` — accounts, roles
- `City → Theatre → Screen → Seat` — physical layout
- `Movie + Person` joined by `MoviePerson` (with role: actor / director / …)
- `Showtime` — `Screen + Movie` at a time
- `ShowtimeSeat` — per-showtime seat state (`AVAILABLE | HELD | BOOKED`)
- `Booking` — final reservation
- `RegistrationOtp`, `PasswordResetCode` — auth-flow records (live codes are in Redis)
