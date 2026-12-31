postman: add 8 geofencing endpoints (Geofences + Location folders)

| Action  | Folder     | Request                          | Status |
|---------|------------|----------------------------------|--------|
| Added   | Geofences  | Upsert Geofence                  | new    |
| Added   | Geofences  | Get Geofence                     | new    |
| Added   | Geofences  | List Geofences                   | new    |
| Added   | Geofences  | Recount Users Inside Geofence    | new    |
| Added   | Geofences  | Delete Geofence                  | new    |
| Added   | Location   | Send Location                    | new    |
| Added   | Location   | Clear Location                   | new    |
| Added   | Location   | Get User Geofences               | new    |

Newman results (staging):
- Geofences: 5/5 requests, 19/19 assertions passed
- Location:  3/3 requests, 9/9 assertions passed

Variables added: `geofence_id` (default: `depot-amsterdam`)

Saved examples per request:
- Upsert Geofence: Create (201), Update (202), Validation Error (400)
- Get Geofence: Geofence found (200), Not Found (404)
- List Geofences: Geofence list (200)
- Delete Geofence: Deleted (204), GeofenceInUse (409)
- Recount Users Inside Geofence: Recount result (200)
- Send Location: Point accepted (202), Missing required field (400), Array body (400)
- Clear Location: Location cleared (204), User not found (404)
- Get User Geofences: User inside geofences (200), User not inside any geofence (200)

Docs vs API mismatches: None
