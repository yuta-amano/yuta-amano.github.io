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

```CPP
/*
  Store sorting weights using 2 bytes per character.

  This function is shared between
  - utf8mb3_general_ci, utf8mb3_bin, ucs2_general_ci, ucs2_bin
    which support BMP only (U+0000..U+FFFF).
  - utf8mb4_general_ci, utf16_general_ci, utf32_general_ci,
    which map all supplementary characters to weight 0xFFFD.
*/
size_t my_strnxfrm_unicode(const CHARSET_INFO *cs, uchar *dst, size_t dstlen,
                           uint nweights, const uchar *src, size_t srclen,
                           uint flags) {
  // my_mb_wc_utf8mb3 is so common that we special-case it; short-circuit away
  // the thunk, and get it inlined.
  if (cs->cset->mb_wc == my_mb_wc_utf8mb3_thunk) {
    return my_strnxfrm_unicode_tmpl(cs, Mb_wc_utf8mb3(), dst, dstlen, nweights,
                                    src, srclen, flags);
  } else {
    // Fallback using a function pointer (which the compiler is unlikely
    // to be able to optimize away).
    Mb_wc_through_function_pointer mb_wc(cs);
    return my_strnxfrm_unicode_tmpl(cs, mb_wc, dst, dstlen, nweights, src,
                                    srclen, flags);
  }
}
```

For `my_mb_wc_utf8mb4`, execution enters the else branch. Since the actual implementation is in `my_strnxfrm_unicode_tmpl`, I will look into that function.

### Definition

```CPP
/*
  Actual implementation of my_strnxfrm_unicode, specialized by the mb_wc
  function (ie., the function that converts multibyte characters to
  one wide character). This is inlined because the call overhead of
  mb_wc() would otherwise be quite large.
*/
template <class Mb_wc>
static inline size_t my_strnxfrm_unicode_tmpl(const CHARSET_INFO *cs,
                                              Mb_wc mb_wc, uchar *dst,
                                              size_t dstlen, uint nweights,
                                              const uchar *src, size_t srclen,
                                              uint flags) {
```

### Arguments

When I execute this SQL query against the database and table described in the "Background" section:
```SQL
select * from users order by name;
```

the arguments inspected in lldb look like this:
```GDB
* thread #40, name = 'connection', stop reason = breakpoint 1.1
       frame #0: 0x0000000102b147f8 mysqld`my_strnxfrm_unicode(cs=0x0000000104728048, dst="\x8f\x8f..."..., dstlen=510, nweights=255, src="ＡＢＣ", srclen=9, flags=128) at ctype-utf8.cc:5109:7
```

(The actual `dst` buffer is filled with \x8f repeated dstlen (510) times, but too long, so I cut and wrote it here.)

- cs: `CHARSET_INFO` (`utf8mb4_general_ci`)
- dst: • the resulting sort key (initially filled with uninitialized `\x8f` bytes)
- dstlen: the length of `dst` (as noted in the `my_strnxfrm_unicode` comment, it "stores sorting weights using 2 bytes per character," so `nweights * 2 = 510`)
- nweights: `max_char_length` (in this case, users.name is varchar(255), so this is 255)
- src: the string to convert to the sort key (in this case, it comes from `user.names`)
- srclen: the length of `src`
- flags: `MY_STRXFRM_PAD_TO_MAXLEN` (it comes from [here](https://github.com/mysql/mysql-server/blob/mysql-8.0.46/sql/filesort.cc#L1304))

### Code
#### Locals

```CPP
  uchar *dst0 = dst; // the pointer to the initial position of `dst`
  uchar *de = dst + dstlen; // the pointer to the end position of `dst`
  const uchar *se = src + srclen; // the pointer to the end position of `src`
```

#### Collation Weight Conversion

This time, `if (cs->state & MY_CS_BINSORT)` evaluates to false because this is not a binary sort, so I will only check the else branch.

```CPP
    const MY_UNICASE_INFO *uni_plane = cs->caseinfo;

    // Do as many whole characters as we can.
    const size_t nweights_fast_path =
        std::min<size_t>((de - dst) / 2, nweights); // 1
    for (size_t i = 0; i < nweights_fast_path; ++i, --nweights) { // 1
      my_wc_t wc;
      int res = mb_wc(&wc, src, se); // 2
      if (res <= 0)  // End of string, or invalid character.
        goto pad; // 3
      src += res;

      my_tosort_unicode(uni_plane, &wc, cs->state); // 4

      dst = store16be(dst, wc); // 5
    }
```

This part converts each character in `src` into a sort key byte sequence using `my_tosort_unicode` (which I also saw in `my_strnncollsp_utf8mb4` ).

1: `nweights_fast_path` is 255 in this case, so the for loop attempts to iterate 255 times.

2: `mb_wc` reads one Unicode character from the current `src` pointer, converts it into a Unicode code point, and assigns it to `wc`.

3: If the result of `mb_wc` indicates the end of the string or an invalid character, it jumps to the padding logic (described later).

4: `my_tosort_unicode` converts the Unicode code point into a collation weight (just like in `my_strnncollsp_utf8mb4` ) and overwrites `wc` with it.

5: Writes the collation weight bytes to the current `dst` pointer and advances the pointer.


#### Padding Space

The final part of `my_strnxfrm_unicode_tmpl` pads the remaining space in dst with `SPACE`s.

```CPP
pad:
  if (dst < de && nweights)  // PAD SPACE behavior.
    dst += my_strxfrm_pad_nweights_unicode(dst, de, nweights);

  if ((flags & MY_STRXFRM_PAD_TO_MAXLEN) && dst < de)
    dst += my_strxfrm_pad_unicode(dst, de);
  return dst - dst0;
```

The resulting `dst` buffer from this function looks like this:

```GDB
# if src = "abc "
(lldb) p dst
(uchar *) 0x0000007a44430634 "\x8f\x8f\...
(lldb) memory read --format x --size 1 --count 510 0x0000007a44430436
0x7a44430436: 0x00 0x41 0x00 0x42 0x00 0x43 0x00 0x20
...
0x7a4443062e: 0x00 0x20 0x00 0x20 0x00 0x20

# if src = "ABC"
(lldb) p dst
(uchar *) 0x0000007a44430429 "\t"
(lldb) memory read --format x --size 1 --count 510 0x0000007a4443022b
0x7a4443022b: 0x00 0x41 0x00 0x42 0x00 0x43 0x00 0x20
...
0x7a44430423: 0x00 0x20 0x00 0x20 0x00 0x20
```

(Since `dst` points to the end of the buffer at this point, memory read needs to start from the beginning of `dst`, which is `0x0000007a44430634 - 510 = 0x0000007a44430436` and `0x0000007a44430429 - 510 = 0x0000007a4443022b` .)

( `0x00 0x20` is the collation weight of a space.)


# Conclusion

I read through part of the MySQL source code for `utf8mb4_general_ci` and confirmed that strings are treated as case-insensitive with PAD SPACE behavior.

Next, I would like to explore the following topics:
- Differences in newer MySQL versions (such as 9.7 or 26.10)
- How indexes work with collations
- How MySQL handles Unicode in detail
