
```
+-------------+        +-----------------+
| items       |        | users           |
+-------------+        +-----------------+
| id          |   +--> | id              |
| seller_id   | --+    | account_name    |
| buyer_id    |        | hashed_password |
| status      |        | address         |
| name        |        | num_sell_items  |
| price       |        | last_bump       |
| description |        | created_at      |
| image_name  |        +-----------------+
| category_id | --+
| created_at  |   |    +---------------+
| updated_at  |   |    | categories    |
+-------------+   |    +---------------+
                  +--> | id            |
                       | parent_id     |
                       | category_name |
                       +---------------+
```
