---
name: designing-apis
description: Gives rules for HTTP APIs and module interfaces that stay compatible and predictable, covering methods and status codes, error bodies, validation, pagination, safe retries, versioning and the contract file. Use when adding or changing an endpoint, a webhook, a request or response schema, a public function, a message format or an SDK surface, and when the user asks to design or review an API. Use before the first edit of a route, a handler signature, a schema or a public interface.
---

# Designing APIs

An interface is good when a client can use it correctly without reading the implementation, and when the next change does not break that client.

## Contract first

Read the existing endpoints and the contract file first, and follow their conventions for naming, casing, errors and paging. Change the contract before the code, such as the OpenAPI document, the schema or the type definitions, and keep both in one change. Specifications move, so confirm the current version of the standard in use with the research skill.

## Methods and status codes

Use each HTTP method for its defined meaning. GET, HEAD and OPTIONS are safe, PUT and DELETE are idempotent, and POST is neither, so a client may repeat only the first five without care. Return the most specific standard status code. Use 400 for a request the client must fix, 401 without valid credentials, 403 without permission, 404 for a missing resource, 409 for a conflict with the current state, 429 with `Retry-After` for a rate limit, and 5xx only for faults on the server side.

## Errors

Return errors as problem details by RFC 9457, with the media type `application/problem+json` and the members `type`, `title`, `status`, `detail` and `instance`, plus fields a client can act on, such as the names of the invalid fields. Keep stack traces, queries and internal names out of the body.

## Input and output

Validate every input at the boundary against the schema and reject what does not match. Return a JSON object at the top level and allow fields you do not list, so fields can be added later.

## Lists

Page every list. Prefer a cursor that is opaque to the client over an offset, since an offset skips or repeats rows when the data changes, and return the cursor of the next page in the response.

## Retries

Make a create or a payment safe to repeat. Accept a key the client chooses for the operation, store the first result under it and return that result for a repeat, and reject a repeat with a different body. The `Idempotency-Key` header is an IETF draft, so name it in the contract when you use it.

## Compatibility

Add optional fields and new endpoints freely. Removing or renaming a field, changing its meaning or type, adding a required input and adding a value to an enum in a response break clients, so they need a new version and a deprecation period. Clients you write ignore fields they do not know.

## Check

Run the contract linter and the tests that call the interface as a client would, and call each changed endpoint once with a valid, an invalid and an unauthorised request.
