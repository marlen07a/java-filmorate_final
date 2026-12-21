# Filmorate

A backend for a social network for movie fans: users rate films, add friends, write reviews and get film recommendations. Built with **Java 21 and Spring Boot 3**, using **JdbcTemplate** with hand-written SQL and an **H2** database.

Team project of five students in the Yandex Practicum Java Developer program. Each of us built several features on a shared codebase through pull requests and code review.

## Features

- **Users and friends:** registration with validation, adding and removing friends, mutual friends.
- **Films:** create, update, delete; genres, age ratings (MPA) and directors.
- **Likes and ratings:** like a film or give it a numeric rating.
- **Popular films:** top N films, filterable by genre and year.
- **Common films:** films two friends both liked.
- **Recommendations:** finds the user who shares the most likes with you and suggests the films they liked that you have not liked yet.
- **Reviews:** write reviews and mark other reviews as useful or not useful; reviews are sorted by usefulness.
- **Search:** by film title, by director, or both.
- **Directors:** a director's films sorted by year, likes or rating.
- **Activity feed:** a log of each user's actions (likes, reviews, friends).
- Global API error handling with clear messages and status codes.

## My part

- **Directors:** the whole feature: `directors` and `films_directors` tables, `DirectorController` with full CRUD, `DirectorService`, and a director's films sorted by year or likes.
- **Popular films filter:** top films filtered by genre and year (`GET /films/popular?count=&genreId=&year=`).
- **User deletion** endpoint.
- **Query optimization:** replaced per-item queries in loops (checking genres and directors, loading films) with single `IN (...)` queries, and switched repeated inserts to `JdbcTemplate.batchUpdate()`.

## Tech stack

Java 21 · Spring Boot 3.2 · Spring JDBC (JdbcTemplate) · H2 · Maven · Lombok · Bean Validation · Postman tests in GitHub Actions

## Run it

Requirements: JDK 21 and Maven.

```bash
git clone https://github.com/marlen07a/java-filmorate_final.git
cd java-filmorate_final
mvn spring-boot:run
```

- API: http://localhost:8080 (for example `GET /films/popular?count=10`)
- H2 console: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:file:./db/filmorate`, user `sa`)

The schema and reference data (genres, MPA ratings) are created on startup from `schema.sql` and `data.sql`.

## Database design

![ER diagram](filmorate.png)

Interactive diagram: [dbdiagram.io](https://dbdiagram.io/d/filmorate-68dda008d2b621e422dc659b)

The schema is normalized to 3NF. Main tables:

| Table | Purpose |
| --- | --- |
| `users` | User accounts |
| `friendships` | Friend links between users, with status |
| `films` | Films |
| `mpa_ratings`, `genres`, `film_genres` | Age ratings, genres and the film–genre link |
| `directors`, `films_directors` | Directors and the film–director link |
| `film_likes` | Likes and ratings |
| `reviews`, `review_likes` | Reviews and their useful / not useful marks |
| `feeds` | User activity feed |

### Example queries

Top 10 popular films:

```sql
SELECT f.id, f.name, f.description, f.release_date, f.duration,
       m.code AS mpa_rating,
       COUNT(fl.user_id) AS likes_count
FROM films f
LEFT JOIN film_likes fl ON f.id = fl.film_id
LEFT JOIN mpa_ratings m ON f.mpa_id = m.id
GROUP BY f.id, m.code
ORDER BY likes_count DESC
LIMIT 10;
```

Mutual friends of users 123 and 456:

```sql
SELECT u.id, u.login, u.name, u.email
FROM users u
JOIN friendships f1 ON u.id = f1.friend_id
                   AND f1.user_id = 123
                   AND f1.status = 'CONFIRMED'
JOIN friendships f2 ON u.id = f2.friend_id
                   AND f2.user_id = 456
                   AND f2.status = 'CONFIRMED';
```
