# Delete a monitor

> Canonical, always current: [ktemia.com/docs/api/hotels/monitors/delete/](https://www.ktemia.com/docs/api/hotels/monitors/delete/). This repository is generated from it.


Delete a hotel price monitor and its history in Python, JavaScript, Go, Ruby, Java, and PHP. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`DELETE /hotels/monitors/{monitorId}`

Stop following a property and delete its history.

Stops following the property and deletes the series with it. There is no undo, so export the history first if you want to keep it - [Price history](https://www.ktemia.com/docs/api/hotels/monitors/history/) with `format=csv` is one call.

Deleting frees the slot immediately. A finished trip does not need deleting to free one: it stops counting against the plan on its own, and is removed 30 days after check-in.

Pausing is the gentler option when you only want the checks to stop: [Update a monitor](https://www.ktemia.com/docs/api/hotels/monitors/update/) with `status: "paused"` keeps everything recorded so far.

## Response fields

- `monitorId` (string, required): The monitor that was deleted.
- `deleted` (boolean, required): Always `true`. Deleting an already-deleted monitor answers `404 MONITOR_NOT_FOUND`.

## Example: Stop following

`DELETE /hotels/monitors/mon_jUwJSI9bHM7V` → 200

Request:

```json
null
```

Response:

```json
{
  "monitorId": "mon_jUwJSI9bHM7V",
  "deleted": true
}
```

Docs: https://www.ktemia.com/docs/api/hotels/monitors/delete/
