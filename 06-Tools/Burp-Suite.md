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

## Repeater exercise

**Question** — If two requests both return `200 OK`, did they return the same items?

In an authorised practice catalogue with numbered pages, I can right-click the first page’s GET request in HTTP history and choose **Send to Repeater**. I send the original once to establish a baseline. Then I change only the page number and send again. Each send makes a new request.

For an offline exercise, use these sample results.

| Query | Status | Response body |
| --- | --- | --- |
| `?page=1` | 200 | `{"page":1,"items":["pen","notebook"]}` |
| `?page=2` | 200 | `{"page":2,"items":["eraser","ruler"]}` |
| `?page=3` | 200 | `{"page":3,"items":[]}` |

1. Which fields confirm that the second page contains different products?
2. Did the third request fail? What would I need to know before reporting a bug?

<details>
<summary>Check my answers</summary>

1. The returned `page` changes from 1 to 2. The new values in `items` confirm that the products changed too. The page number alone would be insufficient evidence.
2. The server reported success and returned an empty list. If the catalogue has only four items, that makes sense at two items per page. I’d check the total item count and expected behaviour for pages beyond the last result.

</details>

[PortSwigger · Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater)

## Scope and site map

One click on **Next** produced four entries in this sample history. Which one tells me what appeared on page 2?

| Host | Request | Response type |
| --- | --- | --- |
| `shop.test` | `GET /catalogue?page=2` | JSON |
| `shop.test` | `GET /assets/app.css` | CSS |
| `images.test` | `GET /ruler.png` | PNG |
| `shop.test` | `GET /cart/count` | JSON |

In this fictional lab, only `https://shop.test/` is in scope.

1. In **Target → Scope**, I add the lab URL and check the scheme, host and path.
2. In **Proxy → HTTP history**, I filter to in-scope items. The image disappears from the filtered view. The stylesheet and cart request still match the host.
3. I select `/catalogue?page=2` and look for `page` and `items` in the response. Filtering by JSON alone would leave two candidates.
4. In **Target → Site map**, I expand the shop host to see how the observed paths fit together. I return to history when I need the order of requests.

A history filter controls what I see. I can't assume that traffic hidden by the filter was blocked.

[PortSwigger · Scope](https://portswigger.net/burp/documentation/desktop/tools/target/scope) · [Site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)

## Decoder

I typed **pen & paper** into the catalogue search box. Why does the request look different?

```http
GET /catalogue?q=pen%20%26%20paper&page=1 HTTP/1.1
Host: shop.test
```

I split the query at the literal `&` first. That gives me two fields, `q` and `page`. I paste only the value of `q` into **Decoder** and apply URL decoding.

| Encoded value | Decoded value |
| --- | --- |
| `pen%20%26%20paper` | `pen & paper` |
| `A%2BB` | `A+B` |
| `50%25` | `50%` |

The encoded `%26` belongs to the search phrase. If I decoded the whole query before splitting it, I could mistake that ampersand for another field separator.

**Try it offline** — For `?q=blue%20pen%20%26%20ink&page=2`, how many parameters are there, and what did the user type?

<details>
<summary>Check my answer</summary>

Two parameters. The search term is `blue pen & ink` and the page is `2`. URL encoding preserves characters during transmission. Anyone with this string can decode it without a secret key.

</details>

[PortSwigger · Decoder](https://portswigger.net/burp/documentation/desktop/tools/decoder)

## Comparer

A customer says the sort button does nothing. Both responses have status `200` and their bodies are the same length. Did the product order change?

**Before sorting**

```json
{"requestId":"a1","items":["ruler","eraser"]}
```

**After choosing alphabetical order**

```json
{"requestId":"a2","items":["eraser","ruler"]}
```

1. I paste the two sample bodies into **Comparer** as separate items. With captured responses I can also right-click each one and choose **Send to Comparer**.
2. I compare the text side by side. For a byte-level question, I use the hex view.
3. I group the differences by what they tell me. The request ID changed between calls. The order inside `items` changed too, and that answers the sorting question.

The server returned the products in alphabetical order. I still need to check the page to see whether the browser displayed them in that order. Comparing the status and length alone would have missed the change.

[PortSwigger · Comparer](https://portswigger.net/burp/documentation/desktop/tools/comparer)

## Practice · Where did my search go?

After I search for **blue pen**, page 1 looks right. I click **Next** and see a notebook. The catalogue should keep the search term when I change pages.

These fictional exchanges are enough to solve the exercise offline. Every response returned `200 OK`.

| Action | GET request | Response body |
| --- | --- | --- |
| Search | `/catalogue?q=blue%20pen&page=1` | `{"page":1,"items":["blue pen A","blue pen B"]}` |
| Click Next | `/catalogue?page=2` | `{"page":2,"items":["eraser","notebook"]}` |
| Repeater check | `/catalogue?q=blue%20pen&page=2` | `{"page":2,"items":["blue pen C"]}` |

1. Which field disappeared between the first two requests?
2. Why is the last pair a better comparison for testing the missing field?
3. What could I report confidently? What still needs investigation?

<details>
<summary>Check my investigation notes</summary>

**Observed** — The browser sent the second request without `q`. The page number advanced correctly.

**Controlled comparison** — In Repeater I keep page 2 fixed and restore only `q=blue%20pen`. Comparer shows that the returned items now match the original search. Comparing the first two rows alone changes both the page and the search term.

**Report** — Searching for “blue pen” and clicking Next drops the search term from the outgoing request. The next page shows unrelated products. I would inspect how the Next link or browser code builds the URL before assigning the cause to a particular component.

</details>
