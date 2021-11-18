![무제 (2)](https://user-images.githubusercontent.com/55920132/142461818-b2f36155-d1e0-472a-957f-155c6d55a638.jpg)

### 변경사항
- post table에 post_online_code 컬럼 추가
- post_online_code은 0, 2, 4, 8 중 하나의 값으로 구성되며 추후 변동될 여지가 없음. 따라서 추후 더 작은 타입(TINYINT)으로 변경 예정 [MySQL 데이터 타입](https://zetawiki.com/wiki/MySQL_%EC%9E%90%EB%A3%8C%ED%98%95)