# Introduction

I often use MySQL, and I usually set the tables to use utf8mb4_general_ci.

I'm curious about what utf8mb4_general_ci is and what it does inside MySQL, so I decided to read the source code.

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

TODO: show query examples of mysql client
