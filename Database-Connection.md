1. Set up a **PostgreSQL** database.

2. Create a database called hyfconnect.

3. Create an `.env` file in the root, and add it in `.gitignore` file before you push your changes to the repository. `.env` file shouldn’t be visible in the remote repository.

4. Place the following information to your .env file:

```shell
PORT=3000
MODE=dev
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hyfconnect
DB_USER=postgres
DB_PASSWORD=1234567 
USE_SSL=false

```
4. You can use `npm run db` script to run the database locally.