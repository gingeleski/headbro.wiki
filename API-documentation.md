headbro is commanded entirely by a REST API.

This page and an [**OpenAPI spec**](https://github.com/gingeleski/headbro/blob/master/swagger.json) are maintained to fully document it.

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
        - *http request destination*
    - `method`
        - optional
            - defaults to `get`
        - string
        - *http request method*
        - valid options are the following (case-insensitive)
            - `get`
            - `post` *unsupported right now*
            - `put` *unsupported right now*
            - `delete` *unsupported right now*
    - `script`
        - optional
            - defaults to none/null
        - string
        - *script you'd like run on the page before writing state to output*
    - `invoke_events`
        - optional
            - defaults to `[]` (none)
        - list of strings
        - *page events you'd like the render service to invoke before writing state to output*
        - valid options are the following (case-insensitive)
            - `click` *unsupported right now*
            - `mouseover` *unsupported right now*
- Output (JSON object)
    - `body`
        - string
        - *response body*
    - `status_code`
        - number/integer
        - *http response status code*
    - `errors`
        - list of strings
        - *error messages written to JS console*
    - `messages`
        - list of strings
        - *info/non-error messages written to JS console*
    - `alerts`
        - list of strings
        - *alert popups*
    - `confirms`
        - list of strings
        - *confirm popups*
    - `prompts`
        - list of strings
        - *prompt popups*

## POST /render/string

- Input (JSON object)
    - `request_string`
        - this or `response_string` is required
        - string
        - "Burp Suite style" request string
    - `response_string`
        - this or `request_string` is required
        - string
        - "Burp Suite style" response string
- Output (JSON object)
    - **This is the same as the** `POST /render` **output(s)**
       
## POST /configure

*Planned, will allow service-wide configuration changes to the driver.*

## GET /cookies

*Planned, will just return all the browser's cookies.*

## POST /cookies/clear

*Planned, will delete cookies, can specify the scope.*