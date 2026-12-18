# Part 0 - Diagrams

## 0.4: New note diagram

User writes a note into the text field on https://studies.cs.helsinki.fi/exampleapp/notes and clicks *Save* (traditional form submit).

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types a note and clicks Save. The form submits with method POST and action new_note

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note (form data: note=...)
    activate server
    Note right of server: Server reads req.body.note, creates {content, date} and pushes it to the notes array
    server-->>browser: 302 Found, Location: /notes (URL redirect)
    deactivate server

    Note right of browser: Browser follows the redirect and reloads the Notes page

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: the css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ..., { "content": "the new note", "date": "..." }]
    deactivate server

    Note right of browser: The browser executes the callback function that renders the notes, including the new one
```

## 0.5: Single page app diagram

User goes to https://studies.cs.helsinki.fi/exampleapp/spa.

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: the css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ... ]
    deactivate server

    Note right of browser: The browser executes the callback function that renders the notes using the DOM API
```

## 0.6: New note in Single page app diagram

User writes a note on https://studies.cs.helsinki.fi/exampleapp/spa and clicks *Save*.

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types a note and clicks Save. The form has no action or method, so the JavaScript submit handler runs
    Note right of browser: The handler calls e.preventDefault() so the page is NOT reloaded
    Note right of browser: The handler creates {content, date}, adds it to the local notes list and redraws the list with the DOM API

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    Note right of browser: Content-Type: application/json, body: {"content": "...", "date": "..."}
    activate server
    Note right of server: Server parses the JSON and stores the new note
    server-->>browser: 201 Created
    deactivate server

    Note right of browser: No redirect and no further requests. The browser stays on the same page
```