## score_users
- ID（INT(10)、AI、PK）
- Name（VARCHAR(20)）
- IdentityID（VARCHAR(64)）
- ContestID（score_items, UNSIGNED_INT）
- TicketID（VARCHAR(64)）
- lastlogin_ip（VARCHAR(40)）
- lastlogin_at（timestamp）
- Laravel (timestamps（create_at、update_at）)

## score_items
- ID（INT(10)、AI、PK）
- Name（VARCHAR(20)）
- Info（TEXT） 
- ContestData......
- TableName（VARCHAR(40)）

## score_$TableName
- ID（INT(10)、AI、PK）
- TicketID（VARCHAR(64)）
- ScoreData......