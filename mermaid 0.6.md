# Tehtävä 0.6
 
```mermaid

sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save

    Note right of browser: JavaScript prevents the default form submission

    Note right of browser: JavaScript adds the new note to the page

    browser->>server: POST /new_note_spa
    activate server

    Note right of server: Server saves the new note

    server-->>browser: HTTP 201 Created
    deactivate server

    Note right of browser: Page is not reloaded

```
