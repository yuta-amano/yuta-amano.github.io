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

The function is here: https://github.com/mysql/mysql-server/blob/mysql-8.0.46/strings/ctype-utf8.cc#L7490

### Definition

The description comment written before the function is:

```CPP
/**

  Compare strings, discarding end space

  If one string is shorter as the other, then we space extend the other
  so that the strings have equal length.

  This will ensure that the following things hold:

    "a"  == "a "
    "a\0" < "a"
    "a\0" < "a "

  @param  cs        Character set pinter.
  @param  s         First string to compare.
  @param  slen      Length of 's'.
  @param  t         Second string to compare.
  @param  tlen      Length of 't'.

  @return Comparison result.
    @retval Negative number, if a less than b.
    @retval 0, if a is equal to b
    @retval Positive number, if a > b
*/
```

The definition of the function is:
```CPP
static int my_strnncollsp_utf8mb4(const CHARSET_INFO *cs, const uchar *s,
                                  size_t slen, const uchar *t, size_t tlen) {
```

### Arguments

When I execute this SQL query against the database and table described in the "Background" section:
```SQL
select * from users where name = "abc";
```

the arguments inspected in lldb look like this:
```GDB
* thread #39, name = 'connection', stop reason = breakpoint 1.1
       frame #0: 0x0000000102b1a434 mysqld`my_strnncollsp_utf8mb4(cs=0x0000000104728048, s="abc", slen=3, t="abc", tlen=3) at ctype-utf8.cc:7493:11
...
* thread #39, name = 'connection', stop reason = breakpoint 1.1
       frame #0: 0x0000000102b1a434 mysqld`my_strnncollsp_utf8mb4(cs=0x0000000104728048, s="ABC", slen=3, t="abc", tlen=3) at ctype-utf8.cc:7493:11
...
* thread #39, name = 'connection', stop reason = breakpoint 1.1
       frame #0: 0x0000000102b1a434 mysqld`my_strnncollsp_utf8mb4(cs=0x0000000104728048, s="abc ", slen=4, t="abc", tlen=3) at ctype-utf8.cc:7493:11
...
* thread #39, name = 'connection', stop reason = breakpoint 1.1
       frame #0: 0x0000000102b1a434 mysqld`my_strnncollsp_utf8mb4(cs=0x0000000104728048, s="ＡＢＣ", slen=9, t="abc", tlen=3) at ctype-utf8.cc:7493:11
```

From the output above, `s` and `slen` seem to come from the database table ( `user.name` values `"abc"` , `"ABC"` , `"abc "` , and `"ＡＢＣ"` ), and `t` and `tlen` seem to come from the `WHERE` clause ( `where name = "abc"` ).

And `cs` looks like this:
```GDB
(const CHARSET_INFO) {
  number = 45
  primary_number = 0
  binary_number = 0
  state = 17345
  csname = 0x00000001033fee65 "utf8mb4"
  m_coll_name = 0x0000000103c7db7e "utf8mb4_general_ci"
  comment = 0x0000000103d93727 "UTF-8 Unicode"
  tailoring = 0x0000000000000000
  coll_param = nullptr
  ctype = 0x00000001041d2d3d ""
  to_lower = 0x00000001041d2e3e ""
  to_upper = 0x00000001041d2f3e ""
  sort_order = 0x00000001041d2f3e ""
  uca = nullptr
  tab_to_uni = 0x0000000000000000
  tab_from_uni = nullptr
  caseinfo = 0x000000010471dff0
  state_maps = 0x0000007835127610
  ident_map = 0x0000007835127810 ""
  strxfrm_multiply = 1
  caseup_multiply = '\x01'
  casedn_multiply = '\x01'
  mbminlen = 1
  mbmaxlen = 4
  ...
}
```

It seems to specify which character set and collation are used here (in this case, `utf8mb4_general_ci` ).

### Code

#### Local Variables

Here are the local variables of this function (I added comments to explain what each value is for):

```CPP
  // return value (as noted in the source code comment: negative, 0, or positive)
  int res;
  // parsed single UTF-8 characters from s and t (Unicode code points)
  my_wc_t s_wc = 0;
  my_wc_t t_wc = 0;
  // end pointers of s and t
  const uchar *se = s + slen, *te = t + tlen;
  // collation weight information
  const MY_UNICASE_INFO *uni_plane = cs->caseinfo;
```

Fully understanding `MY_UNICASE_INFO` requires diving deep into the Unicode implementation, so for now, I'll simply leave it as "Unicode collation rules."

#### Comparing Unicode

The next part is like this:
```CPP
  while (s < se && t < te) { // 1
    int s_res = my_mb_wc_utf8mb4(&s_wc, s, se); // 2
    int t_res = my_mb_wc_utf8mb4(&t_wc, t, te); // 2

    if (s_res <= 0 || t_res <= 0) { // 3
      /* Incorrect string, compare bytewise */
      return bincmp_utf8mb4(s, se, t, te); // 3
    }

    my_tosort_unicode(uni_plane, &s_wc, cs->state); // 4
    my_tosort_unicode(uni_plane, &t_wc, cs->state); // 4

    if (s_wc != t_wc) { // 5
      return s_wc > t_wc ? 1 : -1; // 5
    } // 5

    s += s_res; // 6
    t += t_res; // 6
  }
```

This is the main part to compare two strings `s` and `t`.

1: Compares characters until either `s` or `t` reaches its end pointer `se` and `te`.

2: Gets the Unicode code points at the current positions of `s` and `t`, and assigns them to `s_wc` and `t_wc` using `my_mb_wc_utf8mb4`.

The return value of `my_mb_wc_utf8mb4` is the byte length of the Unicode character, so `s` and `t` are advanced by that amount in step 6 (to check next characters).

For example, depending on the current character in `s`:
- If it is `a`, then `my_mb_wc_utf8mb4` assigns `0x61` to `s_wc` and returns `1`
- If it is `b`, then `my_mb_wc_utf8mb4` assigns `0x62` to `s_wc` and returns `1`
- If it is `Ａ`, then `my_mb_wc_utf8mb4` assigns `0xFF21` to `s_wc` and returns `3`

The internal logic of `my_mb_wc_utf8mb4` seems to go deep into Unicode, so I'll skip reading it here as well.

3: Compares the strings bytewise if `my_mb_wc_utf8mb4` fails and returns 0 or less.

`bincmp_utf8mb4` is a function that simply compares two strings using `memcmp` based on their lengths: https://github.com/mysql/mysql-server/blob/mysql-8.0.46/strings/ctype-utf8.cc#L7141

```CPP
static inline int bincmp_utf8mb4(const uchar *s, const uchar *se,
                                 const uchar *t, const uchar *te) {
  int slen = (int)(se - s), tlen = (int)(te - t);
  int len = std::min(slen, tlen);
  int cmp = memcmp(s, t, len);
  return cmp ? cmp : slen - tlen;
}
```

4: Converts the Unicode code points of `s` and `t` into collation weights using `my_tosort_unicode`.

`my_tosort_unicode` returns a collation weight (sort value), which will be used for comparison later. Since the implementation of `my_tosort_unicode` requires deep knowledge of Unicode, I will skip it here as well.

5: Compares the collation weights obtained in step 4 and returns the result if they differ.

6: Advances to the next characters.

#### Comparing the Rest

The final part of `my_strnncollsp_utf8mb4` (shown below) checks the remaining characters of s and t if their lengths are different (if they are the same, the strings are considered equal).

```CPP
  slen = (size_t)(se - s);
  tlen = (size_t)(te - t);
  res = 0;

  if (slen != tlen) {
    int swap = 1;
    if (slen < tlen) {
      slen = tlen;
      s = t;
      se = te;
      swap = -1;
      res = -res;
    }
    /*
      This following loop uses the fact that in UTF-8
      all multibyte characters are greater than space,
      and all multibyte head characters are greater than
      space. It means if we meet a character greater
      than space, it always means that the longer string
      is greater. So we can reuse the same loop from the
      8bit version, without having to process full multibute
      sequences.
    */
    for (; s < se; s++) {
      if (*s != ' ') return (*s < ' ') ? -swap : swap;
    }
  }
  return res;
```

The important part is here:

```CPP
    for (; s < se; s++) {
      if (*s != ' ') return (*s < ' ') ? -swap : swap;
    }
```

This code ensures that the comparison ignores trailing spaces.


# my_strnxfrm_unicode

TODO
