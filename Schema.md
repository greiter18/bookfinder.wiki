# Database Schema

## users


| column      | Data Type | validations     |
| :---        |    :----:   |          ---: |
| id      | integer       | presence   |
| email   | string        | presence    |
| password  | string        | presence    |
| created_at   | datetime        | presence    |


## books

| column      | Data Type | validations     |
| :---        |    :----:   |          ---: |
| id      | integer       | presence   |
| title   | string        | presence    |
| author   | string        | presence    |
| link   | string        | presence    |
| image   | string        | presence    |


## wishlist

| column      | Data Type | validations     |
| :---        |    :----:   |          ---: |
| id      | integer       | presence   |
| book_id      | integer       | presence   |
| user_id      | integer       | presence   |
| created_at   | datetime        | presence    |

## readlist

| column      | Data Type | validations     |
| :---        |    :----:   |          ---: |
| id      | integer       | presence   |
| book_id      | integer       | presence   |
| user_id      | integer       | presence   |
| rating     | integer       | presence   |
| created_at   | datetime        | presence    |

