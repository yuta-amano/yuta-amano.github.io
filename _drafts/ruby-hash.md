# Introduction

I often use Ruby, especially its `Hash` class.

In this article, I will dive into the source code of Ruby's `Hash`.

Note: This article is based on Ruby 4.0.10, the latest stable version.


# Background

Ruby's `Hash` class: https://docs.ruby-lang.org/en/master/Kernel.html#method-i-Hash

It is a key-value data structure (similar to a dictionary or map in other languages): https://docs.ruby-lang.org/en/master/Hash.html

```Ruby
irb(main):002> a = {x: 1, y: "text", z: [1, 2, 3], w: {b: "inside"}}
=> {x: 1, y: "text", z: [1, 2, 3], w: {b: "inside"}}
irb(main):003> a[:x]
=> 1
irb(main):004> a[:y]
=> "text"
irb(main):005> a[:z]
=> [1, 2, 3]
irb(main):006> a[:w]
=> {b: "inside"}
irb(main):007> a[:w][:b]
=> "inside"
irb(main):008> a[:new] = 2
=> 2
irb(main):009> a
=> {x: 1, y: "text", z: [1, 2, 3], w: {b: "inside"}, new: 2}
irb(main):010> a[:x] *= 10
=> 10
irb(main):011> a
=> {x: 10, y: "text", z: [1, 2, 3], w: {b: "inside"}, new: 2}
```


# Hash Object Creation

Let's take a look at the instruction sequence ( `ISeq` ):

```Ruby
irb(main):014> RubyVM::InstructionSequence.compile('{}').disasm
=> "== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,2)>\n0000 newhash                                0                         (   1)[Li]\n0002 leave\n"
```

It looks like the `newhash` instruction is used when creating a new `Hash` with `{}`.

`newhash` is in insns.def: https://github.com/ruby/ruby/blob/v4.0.10/insns.def#L583-L601

```C
/* put new Hash from n elements. n must be an even number. */
DEFINE_INSN
newhash
(rb_num_t num)
(...)
(VALUE val)
// attr bool leaf = false; /* has rb_hash_key_str() */
// attr rb_snum_t sp_inc = 1 - (rb_snum_t)num;
{
    RUBY_DTRACE_CREATE_HOOK(HASH, num);

    if (num) {
        val = rb_hash_new_with_size(num / 2);
        rb_hash_bulk_insert(num, STACK_ADDR_FROM_TOP(num), val);
    }
    else {
        val = rb_hash_new();
    }
}
```

It looks like `rb_hash_new` is called when there are no elements, like `{}`, so I'll focus on `rb_hash_new` for now.

### rb_hash_new (hash_alloc_flags)

https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1483-L1487
```C
VALUE
rb_hash_new(void)
{
    return hash_alloc(rb_cHash);
}
```

https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1468-L1473
```C
static VALUE
hash_alloc(VALUE klass)
{
    /* Allocate to be able to fit both st_table and ar_table. */
    return hash_alloc_flags(klass, 0, Qnil, sizeof(st_table) > sizeof(ar_table));
}
```

https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1455-L1466
```C
static VALUE
hash_alloc_flags(VALUE klass, VALUE flags, VALUE ifnone, bool st)
{
    const VALUE wb = (RGENGC_WB_PROTECTED_HASH ? FL_WB_PROTECTED : 0);
    const size_t size = sizeof(struct RHash) + (st ? sizeof(st_table) : sizeof(ar_table));

    NEWOBJ_OF(hash, struct RHash, klass, T_HASH | wb | flags, size, 0);

    RHASH_SET_IFNONE((VALUE)hash, ifnone);

    return (VALUE)hash;
}
```

OK, so the main logic of `rb_hash_new` is in `hash_alloc_flags`. Let's take a look.

Understanding `%WB_PROTECTED%` and `NEWOBJ_OF` requires understanding Ruby's GC, which is a bit too complex for me right now. So for now, I'll leave it at the high-level understanding that "they are used to safely create an `RHash` object managed by the GC".

https://github.com/ruby/ruby/blob/v4.0.10/internal/hash.h#L53-L56
```C
struct RHash {
    struct RBasic basic;
    const VALUE ifnone;
};
```

`ifnone` is the default value, which is `Qnil` in this case because the hash is created with `{}` (no default value specified).


`struct RBasic basic` holds the basic metadata of the object. In this case, `flags` is set to `T_HASH`, and `klass` is set to `rb_cHash`.

`struct RBasic` : https://github.com/ruby/ruby/blob/v4.0.10/include/ruby/internal/core/rbasic.h#L64-L92


### st_table / ar_table

I saw `st_table` and `ar_table` in `hash_alloc` and `hash_alloc_flags` .

https://github.com/ruby/ruby/blob/v4.0.10/include/ruby/st.h#L79-L95
```C
struct st_table {
    /* Cached features of the table -- see st.c for more details.  */
    unsigned char entry_power, bin_power, size_ind;
    /* How many times the table was rebuilt.  */
    unsigned int rebuilds_num;
    const struct st_hash_type *type;
    /* Number of entries currently in the table.  */
    st_index_t num_entries;
    /* Array of bins used for access by keys.  */
    st_index_t *bins;
    /* Start and bound index of entries in array entries.
       entries_starts and entries_bound are in interval
       [0,allocated_entries].  */
    st_index_t entries_start, entries_bound;
    /* Array of size 2^entry_power.  */
    st_table_entry *entries;
};
```

https://github.com/ruby/ruby/blob/v4.0.10/internal/hash.h#L44-L51
```C
typedef struct ar_table_struct {
    union {
        ar_hint_t ary[RHASH_AR_TABLE_MAX_SIZE];
        VALUE word;
    } ar_hint;
    /* 64bit CPU: 8B * 2 * 8 = 128B */
    ar_table_pair pairs[RHASH_AR_TABLE_MAX_SIZE];
} ar_table;
```

Let's look at this line in `hash_alloc` again:

```
/* Allocate to be able to fit both st_table and ar_table. */
return hash_alloc_flags(klass, 0, Qnil, sizeof(st_table) > sizeof(ar_table));
```

Roughly speaking, whether `st_table` or `ar_table` is used here depends on their `struct` sizes, which vary depending on the environment Ruby runs on. In typical environments (such as Linux web servers and macOS), `ar_table` is chosen for a simple hash like `{}`.
