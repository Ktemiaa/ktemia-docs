# The Hotel review object

> Canonical, always current: [ktemia.com/docs/api/objects/hotel-review/](https://www.ktemia.com/docs/api/objects/hotel-review/). This repository is generated from it.


One guest review, scored on the same 0–10 scale as the hotel.

A review is one guest’s stay. `score` is 0–10. `positive`, `negative`, and `comment` are whichever of those the review published.

## Attributes

- `id` (string, required): Review id.
- `score` (number, optional): Score on a 0–10 scale, the same scale as `rating.score` on a hotel.
- `label` (string, optional): Short label for the score, for example `Excellent`.
- `date` (string, optional): Month of the stay, `YYYY-MM`.
- `positive` (string, optional): What the guest liked.
- `negative` (string, optional): What the guest disliked.
- `comment` (string, optional): A single comment when the review is not split into positive and negative.

## Example

```json
{
  "id": "Fvi_-qEBi1K4SmDc6wQC",
  "score": 10,
  "label": "Excellent",
  "date": "2026-11",
  "positive": "I've stayed here before and it is genuinely excellent. The staff are very attentive, rooms very well appointed and overall there is attention to detail and little things to make the stay special. Highly recommend.",
  "negative": "Nothing!",
  "comment": null
}
```

Docs: https://www.ktemia.com/docs/api/objects/hotel-review/
