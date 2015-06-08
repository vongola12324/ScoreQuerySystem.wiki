## Users
- ID（INT(10)、AI、PK）
- Name（VARCHAR(20)）
- IdentityID（VARCHAR(64)）
- ContestID（contests_id, UNSIGNED_INT）
- TicketID（VARCHAR(64)）
- lastlogin_ip（VARCHAR(40)）
- lastlogin_at（timestamp）
- Laravel (timestamps（create_at、update_at）)

## Contests
- ID（INT(10)、AI、PK）
- Name（VARCHAR(20)）
- Info（TEXT）
- Subject_list（TEXT）

Subject_list Model:  
```json
{
    "English" : "英文",
    "Chinese" : "中文",
    "Math"    : "數學"
}
```
## Scores
- ID（INT(10)、AI、PK）
- ContestID（contest_id, UNSIGNED_INT）
- UserID（users_id, UNSIGNED_INT）
- ScoreData_list（TEXT）

ScoreData_list Model:  
```json
{
    "English" : 100,
    "Chinese" : 80,
    "Math"    : 90
}
```