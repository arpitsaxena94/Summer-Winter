# Dog Photo Journal — Java Spring Boot + Maven + MySQL
Based on the uploaded Dog Photo Journal Chrome app.

## Features
- Add dog name, date, photo and caption
- Gallery view, photo download and delete
- Responsive frontend matching the original green/cream design
- MySQL stores memory records; image files are stored in `uploads/`

## Requirements
JDK 17+, Eclipse IDE, Maven, and MySQL 8+ (or Docker Desktop).

## Run in Eclipse
1. Start MySQL. Easiest: open a terminal in this folder and run `docker compose up -d`.
2. Eclipse → File → Import → Maven → Existing Maven Projects.
3. Select this project folder (the folder containing `pom.xml`) → Finish.
4. Wait for Maven dependencies to download.
5. Open `DogPhotoJournalApplication.java` → Run As → Java Application.
6. Visit `http://localhost:8080`.

## Local MySQL instead of Docker
Run:
```sql
CREATE DATABASE dog_photo_journal;
CREATE USER 'dogjournal'@'localhost' IDENTIFIED BY 'dogjournal123';
GRANT ALL PRIVILEGES ON dog_photo_journal.* TO 'dogjournal'@'localhost';
FLUSH PRIVILEGES;
```
Then run the main Java class.

## Notes
- Database settings are in `src/main/resources/application.properties`.
- Back up both the MySQL database and `uploads/` to preserve photos.
- Starter project has no login/authentication; add security before public deployment.
