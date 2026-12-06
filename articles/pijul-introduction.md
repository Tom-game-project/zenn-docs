---
title: "にわかと始めるPatch based VCS入門 Pijul編"
emoji: "👻"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [pijul, vcs]
published: false
---

西新宿ctfアドベントカレンダー2026 6日目

https://adventar.org/calendars/13231

また、ここにのせる図はLT会の時に使ったものを流用している

https://connpass.com/event/396410/

## pijulとは？

今年の夏頃、新しいVersion Control System(VCS)を使い始めようと考え、Pijulに入門した。

まず、VCSという言葉を知らない人は意外と多い。多くの人にとって普段使う主要なVCSというのはgitだろう。改めてgit以外のVCSを選択しなければ、gitはgitなのでそれがVCSの一つであるということを意識しないのかもしれない。

git以外の多くのVCSの説明は、コマンドラインの操作をgitとの対比で説明する場合があるが、Pijulではもしかしたらそのような説明は適切ではないかもしれない。

かくいうPijul公式も、トップページにgitとの操作の対比を書いているが、私が触ってみた感じでは大きく概念が違う。

今回は、Pijulを触るときのふんわりとした概念をつかもう。

VCSには、patch basedかsnapshot basedかという分類がされるときがある。

大雑把に言えばsnapshot basedなVCSは、歴史を記録する。patch basedなVCSは変更の差分を記録する。

gitやfossil, mercurialはsnapshot basedなVCS

pijulやDarcsはpatch basedなVCSだ。

patch basedなVCSにとってリポジトリとは変更差分の集合(set)である。gitと大きく違う点はここだ。

pijulはpatch theoryというものに基づいて作られたらしい。patch theoryから導き出されるpatchの性質の一つに「お互いに依存し合わないpatch同士の適用は順番を変えても問題ない」というものがある。

ここではもう一つ、「お互いに依存し合うpatchは適用の順序を考えなくてはならない」ということもわかるかもしれない。

pijulはpatch同士が持つ依存関係を計算し、record(gitで言うとcommit、もうすこし正確めな表現をするとリポジトリのパッチ集合に新たなパッチを追加する)操作によってリポジトリに記録する。

pijulにおける操作はすべて、集合の演算になる。その操作を知ると、pijulの非常に美しい概念が見えてくる。

![Pijulのリポジトリは集合](/images/pijul_for_beginner/pijul_is_set.jpg)

以下に続くコマンドの説明のセクションでは、主に上の図を使うが、patch間に存在する依存関係は省略している。

実際はpatch同士に以下のような依存関係が生じる。

![pijulの依存グラフ](/images/pijul_for_beginner/dep.png)

パッチの依存関係は有向非巡回グラフ(DAG)になる。

pijulの操作で新しいpatchを追加したり抜いたりする場合には、依存関係に基づいた有効な操作になるようにpatchが追加されたり、不正操作が中断されたりする。

## `pijul channel`

```sh
# パッチ集合をすべて表示する
$ pijul channel
  channelX
  channelY
* main
```

いまいる集合の名前の左横に`*`が表示される。
下の画像がchannelの概念でchannelはリポジトリという全部の集合のうちの部分集合に名前を付けたもので、ブランチのように切り替えたりすることができる。

![pijul channelの説明](/images/pijul_for_beginner/pijul_channel.jpg)

## `pijul channel switch`

```sh
# 現在のchannelを確認
$ pijul channel
* channelX
  channelY
  main
# switch channelX -> channelY
$ pijul channel switch channelY
```

上のコマンドでchannelを変更することができる。

![pijul channel switch](/images/pijul_for_beginner/pijul_channel_switch_X.jpg)
これが

![pijul channel switch](/images/pijul_for_beginner/pijul_channel_switch_Y.jpg)
こうなる

## `pijul record`

```sh
$ pijul record <file1> <file2> ...
```

変更したファイルを新しいpatchとして今のchannelに取り込む。

![pijul recordの説明画像](/images/pijul_for_beginner/pijul_record.jpg)

## `pijul unrecord`

```sh
$ pijul unrecord <patch hash>
```

channelから、patchを抜きたいときに使うコマンド。他のpatchを道連れにしなければいけない(子patchを持つ)patchの場合は、エラーとなって止まってくれる。

gitのrevertとは違い、打ち消すpatchをさらに追加するのではなく、ただ素朴に集合から追い出すシンプルな挙動。

![pijul unrecordの説明画像](/images/pijul_for_beginner/pijul_unrecord.jpg)

## `pijul apply`

```sh
$ pijul apply <patch hash>
```

hashでpatchを指定して、今のchannelに取り込む。patchを当てるのに他のpatchも必要な場合は、自動でpijulが計算して、必要なpatchも当ててくれる。

![pijul applyの説明画像](/images/pijul_for_beginner/pijul_apply.jpg)

## `pijul channel new`

新しいchannelを作成したい時に使うコマンドの一つ。空のchannelに名前を付けて作成する。

```sh
$ pijul channel new <new channel name>
```

![pijul channel newの説明画像](/images/pijul_for_beginner/pijul_channel_new.jpg)

## `pijul fork`

新しいchannelを作成したい時に使うコマンドの一つ。今のchannelと全く同じpatch集合の別の集合を作り名前をつける。

```sh
$ pijul fork <new channel name>
```

![pijul forkの説明画像](/images/pijul_for_beginner/pijul_fork.jpg)

## gitと比較したpijul

### pijulにはmerge commitという概念がない

pijulにmerge commitという概念はない。あるchannelに他のchannelの変更差分を適用する場合はapplyを使う。

すべての状態はchannelという集合にどのpatchが含まれたかということだけである。そのため、たとえコンフリクトを生むようなpatchの選び方があってもそれによって作られた状態はpijulでは有効な状態として受理される。もしコンフリクト解決をしたい場合は、それを解決するpatchを新たに当てる必要がある。

### pijulにはcheckoutという概念がない

pijulには`pijul log`という`git log`と出力も非常によく似たコマンドがある。

それ故、`pijul log`で出力されたrecordは過去のある一点のある状態のような気がしてしまうかもしれないが、そうではない。`pijul log`で出力されるのはあくまでrecordであり、そのchannelに含まれるpatchである。

pijulを使うにあたっては、「過去のある地点まで戻りたい」ではなく「今いるchannelからどのpatchを抜けばバグがなくなるか、またはどのpatchをapplyすればバグがなくなるか？」みたいなモチベーションで使うとよいかもしれない。

### pijulには時系列が無い

patchの着脱によってリポジトリの状態が表現されるため、時間的な連なりを最初から表現しようとしていない。もしpijulにtag機能などが実装されれば、かなり便利になるのではないかと思う。

夏ごろ、コミュニティでtag機能の実装予定についてきいたら、実装するつもりがありそうという感覚を受けた。期待できるかもしれない。

![tag機能](/images/pijul_for_beginner/tag_feature.png)

### pijulにはステージングエリアが無い

gitのステージングエリアが特徴的なだけな気もしている。

## まとめ

pijulはいいぞ！

