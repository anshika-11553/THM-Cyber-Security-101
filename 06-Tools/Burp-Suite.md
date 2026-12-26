# Burp Suite · The Basics

[← Module 6 · Tools](README.md)

When I click **Next** on a catalogue page, how does the server know which items to return? Burp Suite lets me inspect the HTTP messages exchanged by my browser and a web application.

| My question | Where I look |
| --- | --- |
| What did the browser send? | Proxy → HTTP history |
| Why is the browser waiting? | Proxy → Intercept, to check for a paused request |
| What changes when I request another page? | Repeater, to resend a request with one change |

## Proxy and HTTP history

Burp Proxy sits between the browser and the server. In Wireshark I can follow packets across the network. In Burp I can select a single HTTP request and read the corresponding response beside it.

1. In **Proxy → Intercept**, open Burp’s browser. I use a dedicated browser session for an authorised practice app.
2. Leave interception off and browse two pages of the catalogue. Burp still records traffic that passes through its proxy.
3. In **Proxy → HTTP history**, narrow the list to the lab host. Find the catalogue request by its path and method. One click can also fetch images and scripts.
4. Select the row and compare the request URL with the response body.

**If the page keeps loading**, I check Intercept first. **Forward** releases a paused request to the server. **Drop** discards it. Turning interception off lets subsequent requests pass without pausing.

I remove cookies, authorization headers and personal data before sharing examples or screenshots.

[PortSwigger · HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history)

## Reading an HTTP exchange

This fictional catalogue returns two items per page. The messages below are simplified examples, so there’s no live site to visit.

**Request**

```http
GET /catalogue?page=1 HTTP/1.1
Host: shop.test
Accept: application/json

```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json
Connection: close

{"page":1,"items":["pen","notebook"]}
```

| Field | What it tells me |
| --- | --- |
| `GET` | The browser asks to retrieve a resource. |
| `/catalogue` | The path identifies the catalogue. |
| `?page=1` | The query string specifies which page to retrieve. |
| `Accept` | The client asks for JSON. |
| `Content-Type` | The server identifies the format it returned. |
| `200 OK` | The server reports success. I still check the body to see which items arrived. |

The blank line after the headers marks the start of the body, if present. Here the request has no body. The response carries the item list in its body.
