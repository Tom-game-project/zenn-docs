---
title: "gleam製パーサーコンビネーターglitterの紹介"
emoji: "✨"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["gleam", "parser"]
published: false
---

西新宿ctfアドベントカレンダー2026 7日目

https://adventar.org/calendars/13231

LLMやエージェントの精度向上によって自分の手でプログラムを書く機会が減ってきた。

もともと私はプログラムを書く時間が好きだったことから、何か自分の手でプログラムを書く題材として最近はパーサーコンビネーターを自作している。

今回はglitterというパーサーコンビネーターの紹介記事を書こうと思う。

https://github.com/Tom-game-project/glitter

![](/images/gleam-parser-combinator/expr.png)
*glitterで作った数式の抽象構文木*

## パーサーコンビネータとは何か？

パーサーというのは何かまとまった入力を意味ごとに解釈してある構造体に詰めて返す関数のことだ。

パーサーコンビネーターは関数であるパーサーを入力しパーサーを返すような関数である。

小さなパーサーを組み合わせて大きなパーサーを作ることが実用的なパーサーを作る上での基本方針となる。

- パーサーの型

```gleam
pub type Parser(i, o, e) = fn(i) -> Result(#(o, i), e)
```

パーサーは基本、型`i`の入力を解釈し消費された部分を引いた型`i`のデータと、解釈された型`i`のデータを元に作られた型oのデータを返す。読めない場合はエラーを返す。

通常、`i`には`String`や`List(Token)`と言ったような具体的な型が入る。

## いろいろなパーサーコンビネーター

以下のようにデータを定義する

```gleam
// 出力の構造体
pub type OutputNode {
  Apple
  Banana
}

// パースエラー
pub type ParseErr {
  ParseErr
}
```

特定の文字列を解釈するパーサーを定義する。
`apple_p`は入力の先頭が`"Apple"`のときのみ受理し`OutputNode.Apple`と解釈するパーサー
`banana_p`は入力の先頭が`"Banana"`のときのみ受理し`OutputNode.Banana`と解釈するパーサー

```gleam
let apple_p = word_p("Apple", Apple, ParseErr)
let banana_p = word_p("Banana", Banana, ParseErr)
```

### `or`コンビネーター

`"Apple"`か`"Banana"`を受理する新しいパーサーを作成

```gleam
let input = "Apple hello world"
let apple_or_banana_p = or_p(apple_p, banana_p)
assert Ok(#(Apple, " hello world")) == apple_or_banana_p(input)
```

類似するパーサーには`choice_p`などがある。

### `then`コンビネーター

`"Apple"`に`"Banana"`が続くパターンのみを受理する新しいパーサーを作成

```gleam
let input = "AppleBanana hello world"
let apple_then_banana_p = then_p(apple_p, banana_p)
assert Ok(#(#(Apple, Banana), " hello world")) == apple_then_banana_p(input)
```

類似するパーサーには`ignorethen_p`、`thenignore_p`などがある。

### `many`コンビネーター

0回以上の`"Apple"`の繰り返しを受理する

```gleam
let input = "AppleAppleApple hello world"
let many_apple_p = many_p(apple_p)
assert Ok(#([Apple, Apple, Apple], " hello world")) == many_apple_p(input)
```

類似するパーサーには`many1_p`などがある。

### `map`コンビネーター

文字列を数字に直したいときや、構造体に詰める処理をするときに使う。

`map_p`, `trymap_p`などがある。

例は`fixed_point_combinator`の例の中に同時に示そう。

### `fixed_point_combinator`関数

再帰的な構造を解釈するためのコンビネーター。

```gleam
pub type Paren {
  Paren(List(Paren))
  A
  B
  Other
}
```

自信を定義に含むような再帰的なパターンを表現できる。

```gleam
let a_p = word_p("A", A, ParseErr)
let b_p = word_p("B", B, ParseErr)
let open_c = word_p("{", Other, ParseErr)
let close_c = word_p("}", Other, ParseErr)
let rec_p =
    fixed_point_combinator(fn (rec_p) {
      [
        a_p,
        b_p,
        open_c
          |> ignorethen_p(
            map_p(rec_p, Paren)
          )
          |> thenignore_p(close_c),
      ]
      |> choice_p(ParseErr)
      |> many_p
    })
  |> thenignore_p(end_p(ParseErr))

let input = "{{A}{ABA}}"
assert Ok(#([Paren([Paren([A]), Paren([A, B, A])])], "")) == rec_p(input)
```

## パーサーコンビネーターを使うメリット

パーサーの実装が、バッカス・ナウア記法(BNF)のような再帰的な見た目になり、仕様の見た目と一致させることができる。

## パーサーコンビネーターを使うデメリット

慣れるまでのストレスが大きい。パーサーコンビネーターを弄くるときのコンパイルエラーは人間には厳しいことが多い。

私が去年初めて触ったパーサーコンビネーターライブラリである[chumsky](https://codeberg.org/zesterer/chumsky)も慣れるまで大変だった。

ただ、最近はAIに書かせることが主流になりつつあり、コンパイルが通れば後は読みやすいコードになるのでそのデメリットも解消するかもしれない。

## glitterを作った理由

楽しいからである。きっかけは先程も出てきた[chumsky](https://codeberg.org/zesterer/chumsky)というRust実装のパーサーコンビネータに出会ったことである。
それからというもの、私はパーサーコンビネータの虜となり今年はこれの他にc++98のtemplateを使ったパーサーコンビネータも作った。(templateが展開されて型がとんでもないことになる)
gleamはマクロは当然、`while` `for` 可変な変数、クラスなどの余分なものを含まず、パーサーコンビネータを実装するのに十分な型システムをもっていると思い実装した。

![cpp98の展開された型](/images/gleam-parser-combinator/cpp_type.webp)
*[cpp98_parser_combinator](https://github.com/Tom-game-project/cpp98_parser_combinator)でurlパーサーを作った時の型*

## これから実装する機能

構文にエラーがあった場合でも可能な限り解釈しつづける復帰可能なパーサーを作ろうと考えている。モダンなコンパイラなどのsyntax errorの表示ができる程度に表現力を高めていきたい

