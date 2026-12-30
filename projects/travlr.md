[Everett De Bree](https://github.com/end613) / CS 465

# Travlr Express

[Source code and screenshots](https://github.com/end613/SNHU_CS-465) · [Run locally](https://github.com/end613/SNHU_CS-465#run-locally)

**Angular · TypeScript · Node.js · Express · Handlebars · MongoDB**

When a staff member changes the price of a trip, the next visitor should see that price without anyone having to edit the public page. I connected two interfaces to the same trip records and tested what happens when someone tries to change a record without signing in.

## One catalog, two interfaces

The public site uses Express and Handlebars to render trip listings on the server. I replaced a local JSON file with a request to the trip API so the public page uses the same data as the Angular application.

In the administrative interface, I built a reusable trip card and a service that sends requests to the API. An editor can load an existing trip by its code, change a field and save the record.

```mermaid
flowchart TD
    V["Visitor"] --> H["Handlebars catalog"]
    E["Editor"] --> A["Angular app"]
    H -->|Read trips| R["Express REST API"]
    A -->|Read trips| R
    A -->|Create, edit or delete| J["Verify sign-in token"]
    J -->|Valid| R
    J -->|Missing or invalid| X["401 Unauthorized"]
    R <--> M["MongoDB"]
```

## Testing a price change

I used the trip code to follow one record from the edit form to the database and back.

| Check | What I verified |
| --- | --- |
| Read a trip | A request for one trip code returned the matching trip. The collection endpoint returned the full list. |
| Save a price | An authenticated update returned HTTP 200. Reopening the edit form showed the saved value. |
| Try an unauthorized edit | The API rejected requests without a valid token with HTTP 401. |

The Angular route guard helps users navigate the application. The Express API checks the token independently, so a request sent directly to the API goes through the same check.

## What I would extend

The current project distinguishes signed-in users from visitors. My next step would be to give editing rights to a separate staff role and test the case where a user signs in successfully but lacks permission to change a trip.

[Trip API routes](https://github.com/end613/SNHU_CS-465/blob/main/app_api/routes/index.js) · [Angular edit form](https://github.com/end613/SNHU_CS-465/blob/main/app_admin/src/app/edit-trip/edit-trip.component.ts) · [Edit form tests](https://github.com/end613/SNHU_CS-465/blob/main/app_admin/src/app/edit-trip/edit-trip.component.spec.ts)
