# Introduction

I often use Ruby, especially its `Hash` class.

In this article, I will dive into the source code of Ruby's `Hash`.

Note: This article is based on Ruby 4.0.10, the latest stable version.


# Background

Ruby's `Hash` class: https://docs.ruby-lang.org/en/master/Kernel.html#method-i-Hash

It is a key-value data structure (similar to a dictionary or map in other languages).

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
