# Statistics

## 2.1 Cover Distribution

Returns aggregate song counts by cover artist type.

```
GET https://api.neurokaraoke.com/api/stats/cover-distribution
```

### Response — `200 OK`

```json
{
  "totalSongs": 1264,
  "neuroCount": 600,
  "evilCount": 350,
  "duetCount": 200,
  "otherCount": 114
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `totalSongs` | int | Total songs across all setlists |
| `neuroCount` | int | Songs covered by Neuro-sama |
| `evilCount` | int | Songs covered by Evil Neuro |
| `duetCount` | int | Duet covers (Neuro & Evil) |
| `otherCount` | int | Other/uncategorized covers |
