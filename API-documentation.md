headbro is commanded entirely by a REST API.

This page ~~and an OpenAPI spec~~ are maintained to fully document it.

## Meta

- Runs on port 9009 by default
- Generally JSON in, JSON out
- Virtually no header requirements on requests
    - Not even `Content-Type` 👨‍🎤 

## POST /render

- Input (JSON object)
    - `url`
        - required
        - string
    - `method`
        - optional
            - defaults to `get`
        - string
        - must be one of the following (case-insensitive)
            - `get`
            - `post` *unsupported right now*
            - `put` *unsupported right now*
            - `delete` *unsupported right now*
    - `invoke_events`
        - optional
            - defaults to `[]` (none)
        - list of strings
        - valid options are the following (case-insensitive)
            - `click` *unsupported right now*
            - `mouseover` *unsupported right now*
- Output (JSON object)
    - `body`
        - string
    - `status_code`
        - number/integer
    - `errors`
        - list of strings
        - error messages written to JS console
    - `messages`
        - list of strings
        - info messages written to JS console
    - `alerts`
        - list of strings
        - alert popups
    - `confirms`
        - list of strings
        - confirm popups
    - `prompts`
        - list of strings
        - prompt popups
       
## POST /configure

*Planned, will allow service-wide configuration changes to the driver.*

## GET /cookies

*Planned, will just return all the browser's cookies.*

## POST /cookies/clear

*Planned, will delete cookies, can specify the scope.*