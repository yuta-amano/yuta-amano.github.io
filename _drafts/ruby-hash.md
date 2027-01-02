# Introduction

I often use Ruby, especially its `Hash` class, so in this article, I will dive into the source code of Ruby's `Hash`.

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

Let's take a look at the instruction sequence ( `ISeq` ) of `{}` :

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

`rb_hash_new` is called when there are no elements, like `{}`, so I'll focus on `rb_hash_new` for now.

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

OK, so the key structure should be `RHash` . Let's take a look.

*Note: Understanding `%WB_PROTECTED%` and `NEWOBJ_OF` requires understanding Ruby's GC, which is a bit too complex for me right now. So for now, I'll leave it at the high-level understanding that "they are used to safely create an `RHash` object managed by the GC".*

https://github.com/ruby/ruby/blob/v4.0.10/internal/hash.h#L53-L56
```C
struct RHash {
    struct RBasic basic;
    const VALUE ifnone;
};
```

`ifnone` is the default value, which is `Qnil` in this case because the hash is created with `{}` (no default value specified).

`struct RBasic` : https://github.com/ruby/ruby/blob/v4.0.10/include/ruby/internal/core/rbasic.h#L64-L92

```C
/**
 * Ruby object's base components. All Ruby objects have them in common.
 */
struct
RUBY_ALIGNAS(SIZEOF_VALUE)
RBasic {

    /**
     * Per-object flags.   Each Ruby object  has its own  characteristics apart
     * from its class.  For instance, whether an object is frozen or not is not
     * controlled by its class.  This is where such properties are stored.
     *
     * @see enum ::ruby_fl_type
     *
     * @note  This is ::VALUE rather than  an enum for alignment purposes.  Back
     *        in the 1990s there were no such thing like `_Alignas` in C.
     */
    VALUE flags;

    /**
     * Class of an object.  Every object has its class.  Also, everything is an
     * object  in Ruby.   This means  classes are  also objects.   Classes have
     * their own classes,  classes  of classes have their classes too,  and  it
     * recursively continues forever.
     *
     * Also note the `const` qualifier.  In Ruby, an object cannot "change" its
     * class.
     */
    const VALUE klass;
```

`struct RBasic basic` holds the basic metadata of the object. In this case, `flags` is set to `T_HASH`, and `klass` is set to `rb_cHash`.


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

This line in `hash_alloc`:

```
/* Allocate to be able to fit both st_table and ar_table. */
return hash_alloc_flags(klass, 0, Qnil, sizeof(st_table) > sizeof(ar_table));
```

Roughly speaking, whether `st_table` or `ar_table` is used here depends on their `struct` sizes, which vary depending on the environment Ruby runs on. In typical environments (such as Linux web servers and macOS), `ar_table` is chosen for a simple hash like `{}`.

# New Hash Key

Next, I would like to check how Ruby adds a new key-value pair to a hash.

```Ruby
irb(main):005> puts RubyVM::InstructionSequence.compile('a = {}; a[:b] = 1').disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,17)>
local table (size: 1, argc: 0 [opts: 0, rest: -1, post: 0, block: -1, kw: -1@-1, kwrest: -1])
[ 1] a@0
0000 newhash                                0                         (   1)[Li]
0002 setlocal_WC_0                          a@0
0004 putnil
0005 getlocal_WC_0                          a@0
0007 putobject                              :b
0009 putobject_INT2FIX_1_
0010 setn                                   3
0012 opt_aset                               <calldata!mid:[]=, argc:2, ARGS_SIMPLE>[CcCr]
0014 pop
0015 leave
=> nil
```

The definition of `Hash#[]=` is here:

https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L7393
```C
    rb_define_method(rb_cHash, "[]=", rb_hash_aset, 2);
```

The definition of `rb_hash_aset` is here:

https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L2922-L2965
```C
/*
 *  call-seq:
 *    self[key] = object -> object
 *
 *  Associates the given +object+ with the given +key+; returns +object+.
 *
 *  Searches for a hash key equivalent to the given +key+;
 *  see {Hash Key Equivalence}[rdoc-ref:Hash@Hash+Key+Equivalence].
 *
 *  If the key is found, replaces its value with the given +object+;
 *  the ordering is not affected
 *  (see {Entry Order}[rdoc-ref:Hash@Entry+Order]):
 *
 *    h = {foo: 0, bar: 1}
 *    h[:foo] = 2 # => 2
 *    h[:foo]     # => 2
 *
 *  If +key+ is not found, creates a new entry for the given +key+ and +object+;
 *  the new entry is last in the order
 *  (see {Entry Order}[rdoc-ref:Hash@Entry+Order]):
 *
 *    h = {foo: 0, bar: 1}
 *    h[:baz] = 2 # => 2
 *    h[:baz]     # => 2
 *    h           # => {:foo=>0, :bar=>1, :baz=>2}
 *
 *  Related: #[]; see also {Methods for Assigning}[rdoc-ref:Hash@Methods+for+Assigning].
 */

VALUE
rb_hash_aset(VALUE hash, VALUE key, VALUE val)
{
    bool iter_p = hash_iterating_p(hash); // 1

    rb_hash_modify(hash); // 2

    if (!RHASH_STRING_KEY_P(hash, key)) { // 3
        RHASH_UPDATE_ITER(hash, iter_p, key, hash_aset, val); // 4
    }
    else {
        RHASH_UPDATE_ITER(hash, iter_p, key, hash_aset_str, val);
    }
    return val;
}
```

#### 1

The definition of `hash_iterating_p` is here: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1333-L1337

```C
static inline bool
hash_iterating_p(VALUE hash)
{
    return iter_lev_in_flags(hash) > 0;
}

static inline unsigned long
iter_lev_in_flags(VALUE hash)
{
    return (unsigned long)((RBASIC(hash)->flags >> RHASH_LEV_SHIFT) & RHASH_LEV_MAX);
}
```

It checks whether the hash is currently being iterated over. I will see why this check is done here later.

#### 2

The definition of `rb_hash_modify` is here: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1610

```C
static void
rb_hash_modify(VALUE hash)
{
    rb_hash_modify_check(hash);
}

static void
rb_hash_modify_check(VALUE hash)
{
    rb_check_frozen(hash);
}
```

So if the hash is frozen, of course, it cannot be modified.

```Ruby
irb(main):012> h = { a: 1 }.freeze
=> {a: 1}
irb(main):013> h[:a] = 2
(irb):13:in '<main>': can't modify frozen Hash: {a: 1} (FrozenError)
        from -e:1:in '<main>'
```

#### 3

`RHASH_STRING_KEY_P` checks whether a key is a `String`. Since I'm using a `Symbol` key this time, execution enters the `if` branch.

#### 4

The definition of `RHASH_UPDATE_ITER` (and `UPDATE_CALLBACK` ) is here: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1716-L1718

```C
#define UPDATE_CALLBACK(iter_p, func) ((iter_p) ? func##_noinsert : func##_insert)

#define RHASH_UPDATE_ITER(h, iter_p, key, func, a) do { \
    tbl_update((h), (key), UPDATE_CALLBACK(iter_p, func), (st_data_t)(a)); \
} while (0)
```

As we saw earlier, `iter_p` comes from `hash_iterating_p`, which returns a boolean indicating whether the hash is currently being iterated over. If it were being iterated over, `UPDATE_CALLBACK` would expand to `func##_noinsert` — and since `func` is `hash_aset` here, that becomes `hash_aset_noinsert`. Otherwise, it resolves to `hash_aset_insert`.

`hash_aset_noinsert` and `hash_aset_insert` are generated by a macro: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L2919

```C
NOINSERT_UPDATE_CALLBACK(hash_aset)
```

That macro's definition is here: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1627

```C
#define NOINSERT_UPDATE_CALLBACK(func)                                       \
static int                                                                   \
func##_noinsert(st_data_t *key, st_data_t *val, st_data_t arg, int existing) \
{                                                                            \
    if (!existing) no_new_key();                                             \
    return func(key, val, (struct update_arg *)arg, existing);               \
}                                                                            \
                                                                             \
static int                                                                   \
func##_insert(st_data_t *key, st_data_t *val, st_data_t arg, int existing)   \
{                                                                            \
    return func(key, val, (struct update_arg *)arg, existing);               \
}
```

The definition of `no_new_key` is here: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1617

```C
static void
no_new_key(void)
{
    rb_raise(rb_eRuntimeError, "can't add a new key into hash during iteration");
}
```

If the hash were being iterated over, `_noinsert` would be selected. It checks `!existing` — that is, whether the target key does not already exist in the hash. If it's a new key ( `!existing` is true), `no_new_key` is called and raises "can't add a new key into hash during iteration".

For example, modifying a hash during iteration raises an error like this:

```Ruby
irb(main):002> h = { a: 1, b: 2 }
irb(main):003> 
irb(main):004* h.each do |key, value|
irb(main):005*   h[:c] = 3 # !existing (new key)
irb(main):006> end
(irb):5:in 'block in <top (required)>': can't add a new key into hash during iteration (RuntimeError)
        from (irb):4:in 'Hash#each'
        from (irb):4:in '<main>'
        from -e:1:in '<main>'
```

But this is ok:

```Ruby
irb(main):007> h = { a: 1, b: 2 }
irb(main):008> 
irb(main):009* h.each do |key, value|
irb(main):010*   h[key] = value * 2 # existing
irb(main):011> end
=> {a: 2, b: 4}
```

I just checked `_noinsert`, which is about updating an existing key, but what I'd like to look into is adding a new key. That should be handled in `_insert`, and it just calls `hash_aset` and `tbl_update`.

### hash_aset and tbl_update

`hash_aset` : https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L2893

```C
static int
hash_aset(st_data_t *key, st_data_t *val, struct update_arg *arg, int existing)
{
    *val = arg->arg;
    return ST_CONTINUE;
}
```

This simply sets `val` for `key` to `arg->arg`. It's called via `rb_hash_aset` -> `RHASH_UPDATE_ITER` -> `tbl_update`.

`tbl_update` : https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1695

```C
static int
tbl_update(VALUE hash, VALUE key, tbl_update_func func, st_data_t optional_arg)
{
    struct update_arg arg = {
        .arg = optional_arg,
        .func = func,
        .hash = hash,
        .key  = key,
        .value = 0
    };

    int ret = rb_hash_stlike_update(hash, key, tbl_update_modify, (st_data_t)&arg);

    /* write barrier */
    RB_OBJ_WRITTEN(hash, Qundef, arg.key);
    if (arg.value) RB_OBJ_WRITTEN(hash, Qundef, arg.value);

    return ret;
}
```

At the beginning of `tbl_update`, `update_arg` is initialized using the arguments passed down from `RHASH_UPDATE_ITER(hash, iter_p, key, hash_aset, val) -> tbl_update(hash, key, hash_aset_insert, (st_data_t)(val))` :
- `.arg` : `val` (the new value to set)
- `.func` : `hash_aset_insert`
-  `.hash` : the target `hash`
-  `.key` : the target `key`

then calls `rb_hash_stlike_update` with that `update_arg` .

`rb_hash_stlike_update` : https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1652

```C
int
rb_hash_stlike_update(VALUE hash, st_data_t key, st_update_callback_func *func, st_data_t arg)
{
    if (RHASH_AR_TABLE_P(hash)) {
        int result = ar_update(hash, key, func, arg);
        if (result == -1) {
            ar_force_convert_table(hash, __FILE__, __LINE__);
        }
        else {
            return result;
        }
    }

    return st_update(RHASH_ST_TABLE(hash), key, func, arg);
}
```

Now I've found `ar_update` and `st_update`, and they should be the main logic for updating hashes.

In the next section, I'll follow `ar_update` rather than `st_update`, since what I want to explore this time is how a simple hash works.

(The rest of `tbl_update`, which calls `RB_OBJ_WRITTEN`, is related to `GC`, so I've left it out of scope for this article.)


### ar_update

`ar_update` : https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L946

I'll read this function part by part.

The first part defines local variables.

```C
    int retval, existing;
    unsigned bin = RHASH_AR_TABLE_MAX_BOUND;
    st_data_t value = 0, old_key;
    st_hash_t hash_value = ar_do_hash(key);
```

I wonder what the `bin` is.

#### bin

The description of `bin` is commended in `st.c` : https://github.com/ruby/ruby/blob/v4.0.10/st.c#L7-L101

To extract the explanation of `bins` and the structure related to it:

```C
   The hash table has two arrays called *bins* and *entries*.

     bins:
    -------
   |       |                  entries array:
   |-------|            --------------------------------
   | index |           |      | entry:  |        |      |
   |-------|           |      |         |        |      |
   | ...   |           | ...  | hash    |  ...   | ...  |
   |-------|           |      | key     |        |      |
   | empty |           |      | record  |        |      |
   |-------|            --------------------------------
   | ...   |                   ^                  ^
   |-------|                   |_ entries start   |_ entries bound
   |deleted|
    -------
```

So the hash table in Ruby has two arrays, `bins` and `entries array`.

Each entry of `entries array` holds `hash` (integer hash value), `key`, and `record` (value of key-value).

The abstraction of `bins`:

```C
   o The bins provide access to the entries by their keys.  The
     key hash is mapped to a bin containing *index* of the
     corresponding entry in the entry array.
```

The role of `bins` should be indexes to access the target entry quickly. If I want to access some entries of a hash, I should get the corresponding `bins` first.

In `ar_update`, it is set `RHASH_AR_TABLE_MAX_BOUND` as an initial value, which is 8 in my MacOS 64 bit environment. 

```C
unsigned bin = RHASH_AR_TABLE_MAX_BOUND;
```

`bin` will be set by `ar_find_entry` in `ar_update`: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L960

```C
bin = ar_find_entry(hash, hash_value, key);
```

`ar_find_entry` and related functions:

```C
static unsigned
ar_find_entry(VALUE hash, st_hash_t hash_value, st_data_t key)
{
    ar_hint_t hint = ar_do_hash_hint(hash_value);
    return ar_find_entry_hint(hash, hint, key);
}

static inline ar_hint_t
ar_do_hash_hint(st_hash_t hash_value)
{
    return (ar_hint_t)hash_value;
}

// Returns the bin index if found, RHASH_AR_TABLE_MAX_BOUND if not found,
// or RHASH_AR_TABLE_CONVERTED_TO_ST_TABLE if #eql? or a Thread converted the hash to st_table.
static unsigned
ar_find_entry_hint(VALUE hash, ar_hint_t hint, st_data_t key)
{
    /* if table is NULL, then bound also should be 0 */

    for (unsigned i = 0; i < RHASH_AR_TABLE_BOUND(hash); i++) {
        const ar_hint_t *hints = RHASH_AR_TABLE(hash)->ar_hint.ary;
        if (hints[i] == hint) {
            ar_table_pair *pair = RHASH_AR_TABLE_REF(hash, i);
            int eq = ar_equal(key, pair->key);
            if (UNLIKELY(!RHASH_AR_TABLE_P(hash))) {
                return RHASH_AR_TABLE_CONVERTED_TO_ST_TABLE;
            }
            if (eq) {
                return i;
            }
        }
    }
    return RHASH_AR_TABLE_MAX_BOUND;
}
// NOTE: I cut the `#if 0` part and some `RB_DEBUG_COUNTER_INC` because I think it is out of the main processing flow.

static int
ar_equal(VALUE x, VALUE y)
{
    return rb_any_cmp(x, y) == 0;
}
```

`ar_equal` just compares two Ruby values (`rb_any_cmp` does that comparation) (if equals, then true).

In the case of `ar_table`, the `hint` seems to be `hash_value` because `ar_do_hash_hint` just returns `hash_value`.

`ar_find_entry_hint` iterates from 0 to `RHASH_AR_TABLE_BOUND` to search for a matching key within the hash. If the key is found, it returns the loop index (i.e., the bin index).

So, `ar_find_entry` returns that bin index.

Next, I should understand what `ar_do_hash` does.

#### ar_do_hash

`ar_do_hash` : https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L411

It calls `rb_any_hash` -> `any_hash`, and get the hash value of the input key.

`any_hash` : https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L171

`any_hash` calculates and returns a hash value based on the type of the key.

In my case, `a[:b] = 1`, the key is a static `symbol`, so I will focus on it.

```C
static inline long
any_hash(VALUE a, st_index_t (*other_func)(VALUE))
{
    VALUE hval;
    st_index_t hnum;

    switch (TYPE(a)) {
      case T_SYMBOL:
        if (STATIC_SYM_P(a)) {
            hnum = a >> (RUBY_SPECIAL_SHIFT + ID_SCOPE_SHIFT);
            hnum = rb_hash_start(hnum);
        }
        else {
        ...
        break;
      case T_FIXNUM:
      case T_TRUE:
      ...
    }
    if ((SIGNED_VALUE)hnum > 0)
        hnum &= FIXNUM_MAX;
    else
        hnum |= FIXNUM_MIN;
    return (long)hnum;
}
```

`STATIC_SYM_P` checks whether the symbol value is static or dynamic. A static or dynamic symbol is like this:

```Ruby
static_symbol = :this_is_static_symbol

dynamic_symbol = "this_will_be_dynamic_symbol".to_sym
# NOTE: if there is already :this_will_be_dynamic_symbol, it could be from the static one
```

If the value is a static symbol, this code calculates the hash value:

```C
hnum = a >> (RUBY_SPECIAL_SHIFT + ID_SCOPE_SHIFT);
hnum = rb_hash_start(hnum);
```

This gets the ID of the static symbol and use it as the hash value. (I think I will follow this "getting ID from VALUE" logic in another article because it seems to be quite deep and interesting.)

I will continue the next part of `ar_update`.

#### existing check (ar_find_entry)

The next part checks existing of the key in the hash: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L959-L974

```C
    if (RHASH_AR_TABLE_SIZE(hash) > 0) {
        bin = ar_find_entry(hash, hash_value, key);
        if (UNLIKELY(bin == RHASH_AR_TABLE_CONVERTED_TO_ST_TABLE)) {
            return -1;
        }
        existing = (bin != RHASH_AR_TABLE_MAX_BOUND) ? TRUE : FALSE;
    }
    else {
        existing = FALSE;
    }

    if (existing) {
        ar_table_pair *pair = RHASH_AR_TABLE_REF(hash, bin);
        key = pair->key;
        value = pair->val;
    }
```

The `else` part should be my case `a = {}; a[:b] = 1` (adding a new key to the no entry hash), but I would like to read the `if` part, too.

`RHASH_AR_TABLE_SIZE` in the `if` condition checks the number of entries in the hash (`h = { a: 1, b: 2, c: 3 }`, then `RHASH_AR_TABLE_SIZE(h)` is 3).

As I saw earlier, `ar_find_entry` searches for the bin index with `hash_value` and `key`. If that bin index is under `RHASH_AR_TABLE_MAX_BOUND` (max bin index), the key exists.

If the key is `existing`, the existing key and value are targeted to update.

Next, I will see the hash updating logic.

#### update func (tbl_update_modify with hash_aset_insert)

The update is done by this part of `ar_update`: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L976

```C
retval = (*func)(&key, &value, arg, existing);
```

Now `func` is `tbl_update_modify`, and `arg->func` is `hash_aset_insert` (== `hash_aset`).

`tbl_update_modify`: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L1668

```C
static int
tbl_update_modify(st_data_t *key, st_data_t *val, st_data_t arg, int existing)
{
    struct update_arg *p = (struct update_arg *)arg;
    st_data_t old_key = *key;
    st_data_t old_value = *val;
    VALUE hash = p->hash;
    int ret = (p->func)(key, val, arg, existing);
    switch (ret) {
      default:
        break;
      case ST_CONTINUE:
        if (!existing || *key != old_key || *val != old_value) {
            rb_hash_modify(hash);
            p->key = *key;
            p->value = *val;
        }
        break;
      case ST_DELETE:
        if (existing)
            rb_hash_modify(hash);
        break;
    }

    return ret;
}
```

It calls `arg->func` (`p->func`) and update the hash key, and that `func` is `hash_aset`, which just sets the value to the new value and returns `ST_CONTINUE`.

So the `switch` condition goes into `case ST_CONTINUE`, and it just updates the `key` and `value` in `arg` (`p`).

#### insert new key (finally)

The `retval` is now `ST_CONTINUE`, so the switch-case of the last part of `ar_update` also goes into `case ST_CONTINUE`.

```C
    switch (retval) {
      case ST_CONTINUE:
        if (!existing) {
            if (ar_add_direct_with_hash(hash, key, value, hash_value)) {
                return -1;
            }
        }
```

`ar_add_direct_with_hash` inserts a new key-value pair to the `hash`: https://github.com/ruby/ruby/blob/v4.0.10/hash.c#L796

```C
static int
ar_add_direct_with_hash(VALUE hash, st_data_t key, st_data_t val, st_hash_t hash_value)
{
    unsigned bin = RHASH_AR_TABLE_BOUND(hash);

    if (RHASH_AR_TABLE_SIZE(hash) >= RHASH_AR_TABLE_MAX_SIZE) {
        return 1;
    }
    else {
        if (UNLIKELY(bin >= RHASH_AR_TABLE_MAX_BOUND)) {
            bin = ar_compact_table(hash);
        }
        HASH_ASSERT(bin < RHASH_AR_TABLE_MAX_BOUND);

        ar_set_entry(hash, bin, key, val, hash_value);
        RHASH_AR_TABLE_BOUND_SET(hash, bin+1);
        RHASH_AR_TABLE_SIZE_INC(hash);
        return 0;
    }
}

static inline void
ar_set_entry(VALUE hash, unsigned int index, st_data_t key, st_data_t val, st_hash_t hash_value)
{
    ar_table_pair *pair = RHASH_AR_TABLE_REF(hash, index);
    pair->key = key;
    pair->val = val;
    ar_hint_set(hash, index, hash_value);
}

static inline void
ar_hint_set(VALUE hash, unsigned int index, st_hash_t hash_value)
{
    ar_hint_set_hint(hash, index, ar_do_hash_hint(hash_value));
}


```

