
# Pagination

Pagination details

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Page` | `double` | Required | Current page number |
| `Limit` | `double` | Required | Items per page |
| `Total` | `double` | Required | Total number of items |
| `TotalPages` | `double` | Required | Total number of pages |
| `HasNext` | `bool` | Required | Has next page |
| `HasPrev` | `bool` | Required | Has previous page |

## Example (as JSON)

```json
{
  "page": 1.8,
  "limit": 128.66,
  "total": 19.52,
  "total_pages": 188.86,
  "has_next": false,
  "has_prev": false
}
```

