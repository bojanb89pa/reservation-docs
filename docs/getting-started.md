# Getting started

## Environment

There is one environment, **staging**. It runs demo data and can be reset at any time.

| | URL |
| --- | --- |
| Resource API | `https://reserva.bojanlab.com/api` |
| Auth API | `https://reserva.bojanlab.com/auth` |
| Booking widget loader | `https://reserva.bojanlab.com/widget.js` |
| Demo partner website | <https://demo-business.bojanlab.com> |

All examples on this site use these URLs. When a production environment exists, it will be added to this
table and staging will stay available as a sandbox.

!!! note "Demo data only"
    Staging contains generated demo businesses and accounts. Do not use real personal data there, and do
    not rely on IDs staying the same after a reset.

## Read public data without a token

Searching businesses, reading their details and checking free slots does not need a token.

### 1. Find a business

`GET /api/v1/search` searches active businesses by name, category and service:

```bash
curl "https://reserva.bojanlab.com/api/v1/search?q=frizer&size=5"
```

```json
{
  "content": [
    {
      "businessId": "2b187165-3c35-4d6f-9edf-a9ec7dc73afe",
      "businessName": "Novosadski Frizer",
      "categoryId": "a0000000-0000-0000-0000-000000000001",
      "city": "Novi Sad",
      "similarityScore": 0.39,
      "imageUrl": null
    }
  ],
  "size": 5,
  "page": 0,
  "totalElements": 1,
  "totalPages": 1
}
```

For a search-as-you-type input, `GET /api/v1/search/suggestions` returns a short ordered list of
suggestions for the text typed so far. Pass `q` (required) and optionally `lang` (BCP 47) for category
names; without it the `Accept-Language` header is used, then `en`. A blank `q` returns an empty list.

```bash
curl "https://reserva.bojanlab.com/api/v1/search/suggestions?q=fri"
```

```json
[
  { "id": "Novi Sad", "name": "Novi Sad", "type": "PLACE" },
  { "id": "a0000000-0000-0000-0000-000000000001", "name": "Hairdresser", "type": "CATEGORY" },
  { "id": "2b187165-3c35-4d6f-9edf-a9ec7dc73afe", "name": "Novosadski Frizer", "type": "BUSINESS" }
]
```

Suggestions are ordered `PLACE`, then `CATEGORY`, then `BUSINESS`. The `id` of a `PLACE` is the city
name; for the other two it is a UUID you can pass to the lookup endpoints below.

Pagination is zero-based (`page`, `size`). Other ways to find businesses are
`GET /api/businesses/search` (filters), `GET /api/businesses/nearby` (coordinates) and
`GET /api/businesses/category/{categoryId}`. Categories come from `GET /api/business-categories`.

To read a single business or category by its ID (for example one returned by search or suggestions), use
`GET /api/businesses/{id}` and `GET /api/business-categories/{id}`. Both need no token and localize the
category name with the `Accept-Language` header (default `en`). An unknown ID returns `404`.

```bash
curl -H "Accept-Language: en" "https://reserva.bojanlab.com/api/businesses/2b187165-3c35-4d6f-9edf-a9ec7dc73afe"
curl -H "Accept-Language: en" "https://reserva.bojanlab.com/api/business-categories/a0000000-0000-0000-0000-000000000001"
```

The business response includes `id`, `name`, `categoryId`, the localized `category`, `imageUrl`,
`status` and `minNoticeMinutes`.

`minNoticeMinutes` is the cancellation deadline of the business: the minimum number of minutes before the
start of a slot that a reservation can still be cancelled. It is `null` when the business has no deadline,
and then cancelling is allowed until the slot starts. The field is also in the business objects returned by
`GET /api/businesses/search` and `GET /api/businesses/category/{categoryId}`. After the deadline, cancelling
is rejected with `422` and the error code `error.reservation.cancellation_deadline_passed`; the message is
localized with `Accept-Language`.

```json
{ "id": "2b187165-3c35-4d6f-9edf-a9ec7dc73afe", "status": "ACTIVE", "minNoticeMinutes": 1440 }
```

The category response includes `id`, `name`, `parentId`, `color` and `symbol`.

### 2. Read locations, services and resources

```bash
BUSINESS=<businessId>
curl "https://reserva.bojanlab.com/api/businesses/$BUSINESS/locations"
curl "https://reserva.bojanlab.com/api/businesses/$BUSINESS/services"
curl "https://reserva.bojanlab.com/api/businesses/$BUSINESS/resources"
```

- A **location** is a physical branch of the business (`GET /api/businesses/{businessId}/locations`).
- A **service** is what a customer books, with its duration rules (`GET /api/businesses/{businessId}/services`).
- A **resource** is who or what performs the service, for example an employee or a chair
  (`GET /api/businesses/{businessId}/resources`).

### 3. Check free slots

`GET /api/resources/{resourceId}/slots` returns fixed-length slots of a resource for one service in a date
range. Dates use `yyyy-MM-dd`:

```bash
curl "https://reserva.bojanlab.com/api/resources/<resourceId>/slots?serviceId=<serviceId>&from=2026-11-05&to=2026-11-05"
```

```json
[
  { "startTime": "2026-11-05T09:00:00", "endTime": "2026-11-05T09:30:00", "status": "AVAILABLE" },
  { "startTime": "2026-11-05T09:30:00", "endTime": "2026-11-05T10:00:00", "status": "CONFIRMED" }
]
```

Only `AVAILABLE` slots can be booked. `PENDING` and `CONFIRMED` slots are taken. Times are local times of
the business location, without a time zone offset.

## Book, list and cancel: you need a token

Creating, reading, downloading and cancelling reservations is done for a user, so these calls need an access token:

| Who books | Endpoints | How to get a token |
| --- | --- | --- |
| A signed-in Reserva user | `POST /api/resources/{resourceId}/reservations`, `GET /api/reservations`, `GET /api/reservations/{id}/calendar.ics`, `POST /api/resources/{resourceId}/reservations/{id}/cancel` | Authorization code flow |
| A partner application, for its own user | `POST /api/client-applications/reservations`, `GET /api/client-applications/reservations`, `GET /api/client-applications/reservations/{id}/calendar.ics` | Token exchange |

To read one reservation, call `GET /api/resources/{resourceId}/reservations/{id}` with an access token. It
returns the reservation with its `startTime`, `endTime`, `resourceId` and `serviceId`; without a valid token
it answers `401`.

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" \
  "https://reserva.bojanlab.com/api/resources/<resourceId>/reservations/<reservationId>"
```

### Download a calendar file

A signed-in Reserva user can download one of their own reservations as an `.ics` file with
`GET /api/reservations/{id}/calendar.ics` and add it to a calendar application. The request has no body and
needs an access token, so a plain link to the URL does not work.

```bash
curl -OJ -H "Authorization: Bearer $ACCESS_TOKEN" -H "Accept-Language: en" \
  "https://reserva.bojanlab.com/api/reservations/<reservationId>/calendar.ics"
```

The response is `200` with these headers:

```http
Content-Type: text/calendar;charset=UTF-8
Content-Disposition: attachment; filename="reservation-<reservationId>.ics"
```

The body is UTF-8 text with CRLF line endings. `Accept-Language` sets the language of the description: only
the primary language code is used (`en-GB` counts as `en`), and a missing or invalid header gives English.

The reservation status decides what you get:

| Reservation | Result |
| --- | --- |
| `CONFIRMED` | A file with `METHOD:REQUEST`, which describes the event. |
| `CANCELLED` after it was confirmed | A file with `METHOD:CANCEL`, which cancels the event. |
| Any other, including cancelled without ever being confirmed | `409` with the error code `error.reservation.calendar_not_available`. |

The reservation response does not tell whether a cancelled reservation was confirmed before, so be ready for
`409` on a `CANCELLED` reservation.

| Status | Meaning |
| --- | --- |
| `401` | The token is missing or invalid. |
| `403` | The token is of the wrong kind for this endpoint. |
| `404` | The reservation does not exist or is not yours (`error.reservation.not_found`). |
| `409` | There is no calendar file for the current status (`error.reservation.calendar_not_available`). |

Error bodies are JSON with `message` (localized with `Accept-Language`) and `code` (which can be `null`), even
when the request sends `Accept: text/calendar`. Check the status before you use the body as a calendar file.

Partner applications use their own endpoint, see
[Partner integration](guides/partner-integration.md#downloading-a-calendar-file).

### Start time in the past

A reservation cannot start in the past. `POST /api/resources/{resourceId}/reservations` and
`POST /api/client-applications/reservations` reject a `startTime` that has already passed in the time zone
of the location with `422` and the error code `error.reservation.start_in_past`. The message is localized
with `Accept-Language`. For services measured in days, only a date before today is rejected, so booking
for today still works after midnight. Offer only the slots returned by the slots endpoint to avoid this error.

```json
{ "message": "The reservation start time has already passed", "code": "error.reservation.start_in_past" }
```

Read [Authentication](authentication.md) next. If you are building a website for a business, the
[booking widget](guides/widget.md) does all of this for you.

## Getting access

Partner registration (a client application, its allowed origins and the business consent) is done by a
Reserva administrator during the preview. There is no self-service sign-up yet.
