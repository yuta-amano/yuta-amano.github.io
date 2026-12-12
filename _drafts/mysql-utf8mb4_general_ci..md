# Introduction

I often use MySQL, and I usually set the tables to use utf8mb4_general_ci.

I'm curious about what `utf8mb4_general_ci` is and what it does inside MySQL, so I decided to read the source code.

Note: Since I am using MySQL 8.0, this article is also based on version 8.0.

# Background

The description of utf8mb4_general_ci (or the "Unicode Character Sets" section) is here:

- https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-sets.html
- https://dev.mysql.com/doc/refman/8.0/en/charset-collation-names.html

In short:

- UTF-8
- 1 to 4 bytes per character
- a general collation
- Case-insensitive

Example:

```SQL
ysql> CREATE TABLE users (
    ->   id INT AUTO_INCREMENT PRIMARY KEY,
    ->   name VARCHAR(255) NOT NULL
    -> ) DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
Query OK, 0 rows affected (0.03 sec)

mysql> insert into users (name) values ("abc"), ("ABC"), ("abc "), ("ＡＢＣ");

Query OK, 4 rows affected (0.00 sec)

mysql> select * from users where name = "abc";
+----+------+
| id | name |
+----+------+
|  1 | abc  |
|  2 | ABC  |
|  3 | abc  |
+----+------+

mysql> select * from users where name = "ABC";
+----+------+
| id | name |
+----+------+
|  1 | abc  |
|  2 | ABC  |
|  3 | abc  |
+----+------+
3 rows in set (0.00 sec)
```


# Character Set Definition

The definition of `utf8mb4_general_ci` is here: https://github.com/mysql/mysql-server/blob/mysql-8.0.46/strings/ctype-utf8.cc#L7758-L7792

There are many members, so I will focus on `&my_collation_utf8mb4_general_ci_handler`.

`my_collation_utf8mb4_general_ci_handler` is an instance of `MY_COLLATION_HANDLER` and defines how strings in this collation are compared and sorted. 

The definition of `my_collation_utf8mb4_general_ci_handler` is here: https://github.com/mysql/mysql-server/blob/mysql-8.0.46/strings/ctype-utf8.cc#L7702-L7714

Here is what each function is for:

| function | description |
| --- | --- |
| `my_strnncoll_utf8mb4` | Compares two strings |
| `my_strnncollsp_utf8mb4` | Compares two strings using PAD SPACE |
| `my_strnxfrm_unicode` | Creates a comparable sort key |
| `my_strnxfrmlen_utf8mb4` | Calculates the sort key length |
| `my_like_range_mb` | Creates a search range for `LIKE` |
| `my_wildcmp_utf8mb4` | Compares strings using wildcards (`%`) |
| `my_strcasecmp_utf8mb4` | Compares null-terminated UTF-8 strings case-insensitively |
| `my_instr_mb` | Finds a substring within a multi-byte string |
| `my_hash_sort_utf8mb4` | Computes a sort hash for the given key |
| `my_propagate_complex` | Always false? |

This time, I will look into two main functions: `my_strnncollsp_utf8mb4` and `my_strnxfrm_unicode` .


# my_strnncollsp_utf8mb4

TODO


# my_strnxfrm_unicode

TODO
