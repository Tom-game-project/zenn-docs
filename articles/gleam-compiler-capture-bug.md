---
title: "Gleamのコンパイラにバグを見つけたので、コントリビュートした話"
emoji: "🐛"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Gleam", "compiler", "OSS"]
published: false
---

## イントロ

最近Gleamでパーサーコンビネータを書いている時にコンパイラのバグを踏み、issueの作成からPRを送りGleamにコントリビュートした

## どんなバグを踏んだか


パーサーコンビネータを作成中に、以下のような関数を作成した。

```gleam
pub fn fixed_point_combinator(f: Fn(Fn(i, o), Fn(i, o))) -> Fn(i, o) {
  fn(x) { f(fixed_point_combinator(f))(x) }
}
```

```gleam

```



