# 테이블 생성
```sql
CREATE TABLE projects (
	id serial PRIMARY KEY,
	name VARCHAR ( 50 ) UNIQUE NOT NULL,
    description VARCHAR ( 255 ),
	created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

# 테이블 삭제 
```sql
DROP TABLE <table이름>;
```
