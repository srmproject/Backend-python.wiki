# row 생성
```sql
INSERT 
    INTO projects 
    (name, created_at, updated_at)
    VALUES (
        'project1', 
        CURRENT_TIMESTAMP,
        CURRENT_TIMESTAMP
    );
```