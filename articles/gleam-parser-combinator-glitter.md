---
title: "Gleam製パーサーコンビネーターglitterの紹介"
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
*glitterで作った数式の抽象構文木([exprを解釈するパーサーの例](https://github.com/Tom-game-project/glitter/blob/bc7736133a3df3da9287472cdb4703717c150016/test/expr.gleam))*

## パーサーコンビネーターとは何か？

パーサーというのは何かまとまった入力を意味ごとに解釈してある構造体に詰めて返す関数のことだ。

パーサーコンビネーターは関数であるパーサーを受け取り、パーサーを返すような関数である。

小さなパーサーを組み合わせて大きなパーサーを作ることが実用的なパーサーを作る上での基本方針となる。

- パーサーの型

```gleam
pub type Parser(i, o, e) = fn(i) -> Result(#(o, i), e)
```

パーサーは基本、型`i`の入力を解釈し、解釈結果から作られた型`o`のデータと、消費された部分を引いた残りの型`i`のデータの組を返す。読めない場合はエラーを返す。

通常、`i`には`String`や`List(Token)`といったような具体的な型が入る。

[cpp98_parser_combinator](https://github.com/Tom-game-project/cpp98_parser_combinator)やRust実装の[chumsky](https://codeberg.org/zesterer/chumsky)と違い、glitterは合成する過程で使用したパーサーコンビネーターごとの構造体を型として持たない。上に定義した関数型としてパーサーとそれが扱う入出力のみを追うため、静的に正しく型を決定させつつも、出来上がるパーサーの型はずっと基本の定義に収まり爆発的に複雑化しない。

Gleamの関数を第一級オブジェクトとして扱うという性質によって、どうやって組み立てたかという不要な情報が消去され必要な入出力のデータだけが残り非常にシンプルになる。

## glitterを作った理由

一番の理由は楽しいからである。きっかけは先程も出てきた[chumsky](https://codeberg.org/zesterer/chumsky)というRust実装のパーサーコンビネーターに出会ったことである。
それからというもの、私はパーサーコンビネーターの虜となり今年はこれの他にC++98のtemplateを使ったパーサーコンビネーターも作った。(templateが展開されて型がとんでもないことになる)

![cpp98の展開された型](/images/gleam-parser-combinator/cpp_type.webp)
*[cpp98_parser_combinator](https://github.com/Tom-game-project/cpp98_parser_combinator)で[URIパーサー](https://github.com/Tom-game-project/cpp98_parser_combinator/blob/9d2f561a8c94ae39475f67b689b4f4f401faff15/example_uri.cpp)を作った時の型*

Gleamはマクロは当然、`while` `for` 可変な変数、クラスなどの余分なものを含まない一方で、パーサーコンビネーターを実装するのに十分な型システムをもっていると思い実装した。

## いろいろなパーサーコンビネーター

以下のようにデータを定義する。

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
`apple_p`は入力の先頭が`"Apple"`のときのみ受理し`Apple`と解釈するパーサー。
`banana_p`は入力の先頭が`"Banana"`のときのみ受理し`Banana`と解釈するパーサー。

```gleam
let apple_p = word_p("Apple", Apple, ParseErr)
let banana_p = word_p("Banana", Banana, ParseErr)
```

### `or`コンビネーター

`"Apple"`か`"Banana"`を受理する新しいパーサーを作成する。

```gleam
let input = "Apple hello world"
let apple_or_banana_p = or_p(apple_p, banana_p)
assert Ok(#(Apple, " hello world")) == apple_or_banana_p(input)
```

類似するコンビネーターには`choice_p`などがある。

### `then`コンビネーター

`"Apple"`に`"Banana"`が続くパターンのみを受理する新しいパーサーを作成する。

```gleam
let input = "AppleBanana hello world"
let apple_then_banana_p = then_p(apple_p, banana_p)
assert Ok(#(#(Apple, Banana), " hello world")) == apple_then_banana_p(input)
```

類似するコンビネーターには`ignorethen_p`、`thenignore_p`などがある。

### `many`コンビネーター

0回以上の`"Apple"`の繰り返しを受理する。

```gleam
let input = "AppleAppleApple hello world"
let many_apple_p = many_p(apple_p)
assert Ok(#([Apple, Apple, Apple], " hello world")) == many_apple_p(input)
```

類似するコンビネーターには`many1_p`などがある。

### `map`コンビネーター

文字列を数字に直したいときや、構造体に詰める処理に使う。

以下のようにNodeのペアを格納する構造体を作る。

```gleam
pub type Pair {
  Pair(first: OutputNode, second: OutputNode)
}
```

例えば先程例で作った`apple_then_banana_p`というパーサーはGleamの`#()`という文法で表現されるタプルで返るが、上に作った構造体に詰めたデータを返すパーサーを新たに作りたいとする。そのときは以下のように使う。

```gleam
let apple_then_banana_map_p = apple_then_banana_p |> map_p(fn(i) {
  let #(first, second) = i
  Pair(first, second)
})
let input = "AppleBanana hello world"
assert Ok(#(Pair(first: Apple, second: Banana), " hello world")) == apple_then_banana_map_p(input)
```

類似するコンビネーターには`trymap_p`などがある。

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

自身を定義に含むような再帰的なパターンを表現できる。

```gleam
let a_p = word_p("A", A, ParseErr)
let b_p = word_p("B", B, ParseErr)
let open_c = word_p("{", Other, ParseErr)
let close_c = word_p("}", Other, ParseErr)
let rec_p =
    fixed_point_combinator(fn(rec_p) {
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

上のプログラムは下に示す文法を解釈する。見た目がほとんど同じことがわかる。

```bnf
Rec  ::= ( "A" | "B" | "{" Rec "}" )*
```

## パーサーコンビネーターを使うメリット

パーサーの実装が、バッカス・ナウア記法(BNF)のような再帰的な見た目になり、仕様の見た目と一致させることができる。

RFCや他の規格などで、BNFが定義されている場合、それを愚直に実装していくだけでパーサーを完成させることができる。

特にglitterを使うと、Gleamのパイプ演算子`|>`や`use`といった文法でネストしがちなパーサーコンビネーターをフラットに表現しやすい。

例えば`use`文法を使うと、上の`map_p`の使用例のプログラムが少しシンプルになる。

```gleam:Before
let apple_then_banana_map_p = apple_then_banana_p |> map_p(fn(i) {
  let #(first, second) = i
  Pair(first, second)
})
```

```gleam:After
let apple_then_banana_map_p = {
  use #(first, second) <- map_p(apple_then_banana_p)
  Pair(first, second)
}
```

[exprを解釈するパーサーの例](https://github.com/Tom-game-project/glitter/blob/bc7736133a3df3da9287472cdb4703717c150016/test/expr.gleam)にはGleamの文法を使った例を多く載せているので参考にしてみてほしい。

## パーサーコンビネーターを使うデメリット

慣れるまでのストレスが大きい。パーサーコンビネーターを弄くるときに遭遇するコンパイルエラーは人間には厳しいことが多い。

私が去年初めて触ったパーサーコンビネーターライブラリである[chumsky](https://codeberg.org/zesterer/chumsky)も慣れるまで大変だった。

ただ、先程も書いたようにglitterは型の爆発が起きることがないので、どのコンビネーターを使ったかを型情報に含めるパーサーコンビネーターとは違い型の不一致によるエラーメッセージも短くシンプルで見やすいと思う。

もう一つの慣れないと解消されないストレスは、コンビネーターの使い方によっては無限ループを引き起こすパターンがあるということだ。

これはglitterに限らずcpp98_parser_combinatorやchumskyにも言えることだが、`many_p`などの常に成功し、一文字も消費しないようなパーサーは特に注意が必要で、基本的にどのパーサーコンビネーターでも使い方によってはコンパイル時に無限ループの原因になっていることに気付けない(Idris2などのtotalityをコンパイル時に証明できる言語なら解決できるかもしれないので、Idris2でもパーサーコンビネーターを実装してみたい)。

## これから実装する機能

構文にエラーがあった場合でも可能な限り解釈し続ける復帰可能なパーサーを作ろうと考えている。モダンなコンパイラなどのsyntax errorの表示ができる程度に表現力を高めていきたい。

