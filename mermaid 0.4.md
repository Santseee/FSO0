# Tehtävä 0.4
 
```mermaid
sequenceDiagram
    participant browser
    participant server
 
    Note right of browser: User writes a note and clicks Save
 
    browser->>server: POST /new_note
    activate server
    Note right of server: Server stores the new note
    server-->>browser: HTTP 302 Redirect
    deactivate server
 
    browser->>server: GET /notes
    activate server
    server-->>browser: Updated HTML page
    deactivate server
```
