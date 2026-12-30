[Everett De Bree](https://github.com/end613) / CS 360

# Weight Trackers

**Android Studio · Java · XML · SQLite**  
[Project repository](https://github.com/end613/SNHU_CS-360) · [Android Studio project archive](https://github.com/end613/SNHU_CS-360/blob/main/Weight%20Trackers.zip)

I built an Android prototype that lets someone record a weight, review past entries and correct mistakes. The main design problem was keeping the log tied to the person using the app.

## From sign-in to the log

1. The login screen starts a local session. The session manager keeps track of the current user ID.
2. The weight log asks the database helper for that user’s entries.
3. The entry screen handles additions and edits. Returning to the log refreshes the table. Deleting an entry requires confirmation.

## How the log selects records

This method comes from `DatabaseHelper.java` in the project archive. The query passes the user ID as a parameter and selects only the columns the table needs.

```java
public Cursor getAllWeightsForUser(int userId) {
    SQLiteDatabase db = getReadableDatabase();
    return db.query(
            TABLE_WEIGHTS,
            new String[]{COL_WEIGHT_ID, COL_DATE, COL_WEIGHT},
            COL_WEIGHT_USER_ID + "=?",
            new String[]{String.valueOf(userId)},
            null, null,
            COL_WEIGHT_ID + " DESC"
    );
}
```

Sorting by entry ID puts the most recently added record first. If someone backfills a reading from last week, that entry still appears at the top. For a chronological trend view, I would sort by measurement date and use the ID to break ties.

## Prototype limits

This is a classroom prototype for sample data. It stores credentials locally in plain text. Before using real accounts, I would replace that login model and make updates and deletions check the active user ID as well as the entry ID.
