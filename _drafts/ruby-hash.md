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
