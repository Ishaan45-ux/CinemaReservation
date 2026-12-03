# Cinema Reservation Platform

A full-stack movie ticket booking platform built with Spring Boot, Thymeleaf, and MySQL. Features role-based access control, interactive seat selection, concurrency management via automated seat soft-locks, and an end-to-end checkout flow.

## Tech Stack
- **Backend:** Java, Spring Boot, Spring MVC, Spring Security
- **Database & ORM:** MySQL, Spring Data JPA, Hibernate
- **Frontend:** Thymeleaf, HTML5, CSS3
- **Validation & Scheduling:** Jakarta Validation, Spring Task Scheduling (`@Scheduled`)

## Features
- **Authentication & Authorization:** Custom `UserDetailsService` with BCrypt password hashing and role-based access control (`ROLE_USER` and `ROLE_ADMIN`) enforced via `SecurityFilterChain`.
- **Admin Catalog Management:** Protected admin dashboard to add and manage movies, theatres, and showtime schedules.
- **Interactive Seat Selection:** Dynamic seat map that queries existing reservations per showtime and disables occupied seats at the view layer.
- **Concurrency & State Management:** Applies a temporary `PENDING` soft-lock when a user initiates checkout, paired with a background `@Scheduled` cleanup service that sweeps and releases abandoned reservations every 60 seconds.
- **Checkout & Booking History:** End-to-end checkout workflow that transitions tickets to `CONFIRMED` status and displays booked tickets on a dedicated "My Tickets" user dashboard.
- **Multi-Layer Validation:** Combines HTML5 client-side constraints, Jakarta Validation annotations (`@NotBlank`, `@Valid`), and relational database constraints to ensure data integrity.

## Architecture
Built as a Server-Side Rendered (SSR) monolith following the **Controller–Service–Repository** pattern:
- **Controllers:** Handle HTTP routing, request parameter extraction, and Thymeleaf `Model` population.
- **Services:** Encapsulate transactional business logic (`@Transactional`) and background scheduling tasks.
- **Repositories:** Extend `JpaRepository` to execute derived queries and relational mappings (`@ManyToOne`) across `User`, `Movie`, `Showtime`, and `Ticket` entities.

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Ishaan45-ux/CinemaReservation](https://github.com/Ishaan45-ux/CinemaReservation)
