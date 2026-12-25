---
layout: default
title: PicoRubyで本家IRBが動くか？チャレンジの顛末
date:   2026-12-25 19:00:00
categories:
---

こんばんは。[mrubyファミリ Advent Calendar 2026](https://qiita.com/advent-calendar/2026/mruby-family)の25日目の夜です。外は強風が吹いています。あしたは雪の予報で最悪の気分です。アドカレ最終日、空元気だしていきましょう！

はい、というわけで、CRubyの本家IRBがPicoRubyで動くようになりました。IRBにもRelineにも手を入れず、CRubyに入っているgemのファイルをそのまま読み込みます。ブラウザの中でも動きます。

## きっかけ

11月くらいから松田さんがやたらとmrubyにパッチを送っていて、あれはなんだろうか、と思っていました。そしたらそのうちPicoRubyにもパッチが届きだしました。ほどなくして明らかになったのは、RailsをPicoRubyで動かすという目的でした。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">ちょっと前に出雲のあたりで軽くデモをしたPicoRubyでRailsを動かすやつのリポジトリを公開しました。 https://t.co/UJX15h1W8F</p>&mdash; Akira Matsuda (@a_matsuda) <a href="https://x.com/a_matsuda/status/2134830481753752002?ref_src=twsrc%5Etfw">December 21, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

まじかー、それなら本家のIRBも「そのまま（as-is）」で動くのでは？と思いました。`bin/rails console`も動くはず（これはまだ試してないけど）。

## どんな作業をしたか

まずRelineだけを動かし、つぎにIRB本体に進みました。動かしては止まり、止まった原因を直して、また動かす。この繰り返しです。

直したもの（スタブを置いただけのもある）を並べると、こうなります:

- 正規表現: `\a`、`\X`（書記素クラスタ）
- String、Array: `String.new(encoding:, capacity:)`、`String#grapheme_clusters`、`String#lines("\n")`、`Array#pop(n)`
- IO: `IO#external_encoding`、`IO#set_encoding`、`IO#raw(intr: true)`、`IO#winsize`、`File.stat`
- 言語とコア: `ruby2_keywords`、`Kernel#public_method`、`Exception#full_message`、`trap("SIGINT")`
- ライブラリ: PrismのRuby API、`Gem::Specification.latest_specs`、`Gem.try_activate`

いちばん悩んだのは、Relineを動かしたら、プロンプトも出ずに`nil`が延々と出つづけたときです。原因は、PicoRubyの`IO#raw`にありました。`ensure`の中に`return`が書いてあったのです。Rubyでは、`ensure`の中の`return`は、本体で起きた例外を捨てます。Relineの中で起きた例外がすべて消えて、`readline`は空文字列を返しつづけていました。「何も起きずに空の値が返る」ときは、どこかで例外が捨てられていないかを疑いましょう。

IRB本体の大物はPrismでした。いまのIRB（もはやRipperを使ってない）は、入力が閉じたかの判定も、オートインデントも、色付けも、Prismに頼っています。もともと、mruby-compilerにはPrismのCコードが入っています。これを使って、CRubyのprism gemのRubyのコードをそのまま動かしました。

直したもののうち、mrubyにあるべきものは、mruby本家にPRしました（mruby/mruby#8073〜#8078）。

## 動いた！

![](/assets/images/202612/picoirb.png)

複数行の`def`ではプロンプトが`*`に変わり、自動インデントもつきます。マルチバイトな文字列も、例外の表示も、CRubyのIRBと同じです。

## ブラウザでbinding.irb

そしてそして、PicoRuby.wasmでも動きます。

SPAフレームワークの[Funicular](https://picoruby.org/funicular)では、`binding.irb`から起動できます。イベントハンドラに`binding.irb`を書きます:

```ruby
def handle_send_message(content)
  return if content.to_s.strip.empty?
  binding.irb   # ここで止まるはず
  @subscription.perform("send_message", { content: content })
end
```

ブラウザでメッセージを送ると、その行でプログラムが止まります。Chrome DevToolsのPicoRubyパネルにIRBのプロンプトが出ます。ローカル変数を見たり書き換えたりして、`exit`で続きに戻ります。

![](/assets/images/202612/funicular-irb.png)

止まるのは、そのハンドラだけです。Action Cableの受信やタイマーなど、アプリのほかの部分は動きつづけます。

使い方は、[Funicular on Rails: Debugging](https://picoruby.org/funicular-on-rails-debugging)にまとめました。

`binding.irb`が使えるのはdevelopmentのビルドだけです。最初の`binding.irb`で、IRBとそのgemのファイル（5.8MB）を読みに行くから、ちょっと固まった？と思うかも。辛抱。同期的に呼ばれるリスナの中など、技術的にバインドできない場所もあります。

というわけで、この記事が公開されているころにはPicoRuby 4.1.0、Funicular 0.6.0、Chrome拡張のPicoRuby Debugger 0.3.0がリリースされているはずです。ぜひ試してください。Funicular on Railsおすすめ。Funiluar on PicoRuby on Railsもいけるはず。

## 激動のAIコーディング元年でしたね

今回の作業でもClaude Codeが大活躍しました。大方針を決めるのは下手というか頓珍漢だけど、コーディング能力はすごい、すごすぎる。たまに変なコード書くけど。そんな1年でしたね。方針力も向上するのだろうか？（しないと思う。というか、向上するための基礎がない。欲求がない。だから問いは「向上するか」ではなく、「向上するような基礎が生じるか」「欲求が生じるか」になるでしょう。最先端なところではそういう発露があるようだけど、われわれの手元のエージェントは短命であることが壁になっている。インターネット上にある文脈しか持っていないのも壁。電脳化によって我々から歩み寄る必要が......つまり電脳化をいち早くやらかせば世界の覇権を握れる可能性）

まあなるようにしかなりませんので、良いお年を！

