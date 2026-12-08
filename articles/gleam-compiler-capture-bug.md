---
title: "Gleamのコンパイラにバグを見つけたので、コントリビュートした話"
emoji: "🐛"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Gleam", "compiler", "OSS"]
published: false
---

## イントロ

最近Gleamでパーサーコンビネータを書いている時にコンパイラのバグを踏み

## どんなバグを踏んだか

```gleam
pub fn fixed_point_combinator(f: Fn(Fn(i, o), Fn(i, o))) -> Fn(i, o) {
  fn(x) { f(fixed_point_combinator(f))(x) }
}
```



