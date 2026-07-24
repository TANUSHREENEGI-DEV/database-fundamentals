#  Database Fundamentals — SQL, NoSQL & MySQL Data Types
---

## What even is a database vs a DBMS

I used to say "database" for everything, but they're actually two different things.

- **Database** = the data itself, kept in an organised way so it can be found.
- **DBMS (Database Management System)** = the software that stores, protects, and manages that data for you. MySQL, PostgreSQL, MongoDB — these are all DBMS. When I "installed MySQL" for my project, I was really installing a DBMS, not a database.

```mermaid
flowchart LR
    A[My data.json data] -->|managed by| B(DBMS - MySQL)
    B --> C[Saves it]
    B --> D[Reads it back]
    B --> E[Keeps it safe]
    B --> F[Handles multiple users]
```

## Language vs Query

Same idea as JavaScript talking to a browser — a DBMS needs a language to talk to it, and SQL is the most common one. A **query** is just one single instruction I send it, like "give me all documents where userId = 3" or "add this new user." Every route in my `resume-api` that reads/writes data is basically sending a query behind the scenes.

## SQL vs NoSQL — picking the right family

This is the part that made me understand *why* MySQL was the right pick for my project instead of MongoDB.

| | SQL (MySQL) | NoSQL (MongoDB) |
|---|---|---|
| Data shape | tables, fixed columns | flexible documents |
| Every record | same columns | can differ record to record |
| Plan the shape upfront? | yes | not required |
| Good for | data with a clear, steady structure | data whose shape keeps changing |

My users and resumes have a predictable shape — a user always has a name, email, password, nothing extra. That's exactly the kind of data SQL is built for. If I were storing something like free-form chat messages or user activity logs where every entry looks different, NoSQL would make more sense.

```mermaid
flowchart TD
    Q{Does my data have a<br/>fixed, predictable shape?}
    Q -->|Yes, like my users/resumes| SQL[SQL - MySQL]
    Q -->|No, shape keeps changing| NoSQL[NoSQL - MongoDB]
```

## RDBMS — where "relational" comes from

MySQL isn't just a SQL database, it's specifically an **RDBMS (Relational Database Management System)** — meaning its tables can be *related* to each other. I already used this without naming it: the `userId` foreign key in my documents/resumes ties each record back to the user who owns it.

```mermaid
erDiagram
    USERS ||--o{ DOCUMENTS : owns
    USERS {
        int id
        string name
        string email
    }
    DOCUMENTS {
        int id
        int userId FK
        string title
    }
```

So MySQL is really three things at once — a DBMS (manages data), a SQL database (uses tables + SQL), and an RDBMS (its tables relate through foreign keys). Same tool, three different angles.

## Structured vs unstructured data

This is basically the reasoning underneath the whole SQL vs NoSQL split.

- **Structured** = fixed, predictable shape → fits neatly in table rows/columns. E.g. a user's name, email, a resume's title.
- **Unstructured** = no fixed shape → doesn't fit tidy columns. E.g. a photo, a video, a long free-text note.

My resume fields (name, email, title) are all structured, which is exactly why MySQL was the right fit for `resume-api` in the first place.

## CHAR vs VARCHAR vs STRING — text storage

This one confused me at first because of the three overlapping names.

| | `CHAR(n)` | `VARCHAR(n)` |
|---|---|---|
| Storage | always reserves `n`, pads with spaces | only stores what's actually used |
| Best for | fixed-size values, like a country code | normal text with varying length — names, emails, titles |

```mermaid
flowchart LR
    subgraph CHAR10 ["CHAR(10) storing 'Tanushree' (9 letters)"]
        direction LR
        c1[T]---c2[a]---c3[n]---c4[u]---c5[s]---c6[h]---c7[r]---c8[e]---c9[e]---c10[pad]
    end
    subgraph VARCHAR10 ["VARCHAR(255) storing the same name"]
        direction LR
        v1[T]---v2[a]---v3[n]---v4[u]---v5[s]---v6[h]---v7[r]---v8[e]---v9[e]
    end
```

And **`STRING` isn't even a MySQL type** — it's a Sequelize thing. When I write `DataTypes.STRING` in a model, Sequelize converts it into `VARCHAR(255)` under the hood. So `STRING` is just the JS-side name for the same `VARCHAR` column MySQL actually creates.

> Rule I'm keeping: VARCHAR for anything that varies in length, CHAR only when every value is genuinely the same size.

## ENUM, BOOLEAN, TINYINT

The other types that came up and where they'd fit in my project:

```js
status: ENUM('active', 'pending', 'deleted')
isVerified: BOOLEAN
```

- **ENUM** — locks a column to a fixed list of values I decide upfront. Useful for something like a document `status` — MySQL literally refuses anything outside the list, so the column stays clean.
- **BOOLEAN** — a plain true/false column, like `isVerified` or `termsAccepted`.
- **TINYINT** — the interesting connection here: MySQL doesn't actually have a separate true/false type under the hood. `BOOLEAN` is stored as `TINYINT(1)` — 1 for true, 0 for false. Two names, one storage.

```mermaid
flowchart LR
    B[BOOLEAN column] -->|stored internally as| T["TINYINT(1)"]
    T -->|1| True[true]
    T -->|0| False[false]
```

Takeaway for my own schema design: pick the tightest type that actually matches the data. A status field shouldn't be free text if it only has 3 valid values — make it an ENUM and let the database enforce it instead of trusting the app code to always send the right string.

## Why bother learning raw SQL when Sequelize writes it for me

This is the part I want to actually remember, not just note down.

- **Debugging** — when a Sequelize query in my `resume-api` misbehaves, turning on logging shows me the actual SQL it generated. I can run that directly in Workbench and see what's really happening instead of guessing.
- **Checking data directly** — I don't need to hit an API endpoint just to confirm a row saved. A quick `SELECT` in Workbench goes straight to the source of truth.
- **Understanding the ORM instead of trusting it blindly** — Sequelize is a convenience layer over SQL, not a replacement for knowing it. Once I know the SQL underneath, it stops feeling like magic.
- **SQL travels, ORMs don't** — the ORM changes project to project, but SQL is the same whether it's MySQL, PostgreSQL, or a totally different job that doesn't even use an ORM.

Basically: Sequelize saves me from writing SQL every day, but the day something breaks or I need to verify the truth directly, SQL is what actually saves me.

---

~**Tanushree**🪼
