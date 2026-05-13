# Notable flows

!!! info "Stub"
    Sequence diagrams to add: registration with OTP, password reset, seat-hold-then-book, booking confirmation email.

## Booking (high level)

1. Guest browses showtimes (public).
2. User picks seats — `BookingController` flips matching `ShowtimeSeat` rows to `HELD` for `booking.hold-ttl-seconds` (default 20s).
3. User confirms — status flips to `BOOKED`, a `Booking` row is written.
4. `BookingConfirmedEvent` fires; `BookingEmailListener` sends a confirmation email asynchronously.
5. Abandoned holds are released by `SeatHoldExpiryService`.
