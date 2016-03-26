## NAME

minhtmltk0 - [tkhtml (tkhtml3)](http://tkhtml.tcl.tk/tkhtml.html) のデモ。ローカル html ビューワー

## SYNOPSIS

Tcl からは以下のように使えます＞

```tcl
source ./minhtmltk0.tcl
set win [minhtmltk .%AUTO%]
pack $win -fill both -expand yes

$win parse {
  <h2>Hello!</h2>
  <input type="submit" value="Hello!!!">
}

$win on submit {
  puts "Hello world!"
}
```

独立したコマンドとして走らせることも出来ます＞

```sh
% ./minhtmltk0.tcl --html='<h2>foo</h2>'

% ./minhtmltk0.tcl --file=index.html
```

## DESCRIPTION

これは tkhtml (tkhtml3) の使い方を解説するためのサンプルの第一弾です。
元々 tkhtml には [hv3](http://tkhtml.tcl.tk/hv3.html) というデモがありますが、
気軽に部品として自分のプロジェクトに取り込むには多機能すぎ、ソース行数も多すぎます。

かと言って、生の tkhtml は `<form>` どころか `<a>` タグのハンドラーすら入っていないので、
そこから自作するのも面倒くさい…

そこで、部品として使いやすいサイズの、 tkhtml のデモを書いてみることにしたのが
このプロジェクトです。

**注意書き:**

* このバージョンは http:// のようなネットワークアクセスを実装していません！
* file:// もまだです！
* イメージタグもまだです！
* css は `<style>` で直接埋め込む方式しか実装していません！
  * css は css2 までです。(tkhtml3 自体の現状)
* submit ボタン要素のハンドラーの API は、実験中のものです。もっと便利な・適切な API を思いついたら突然変更するかもしれません。

## Dependencies

* Tcl 8.5
* tcllib (snit)
* Tkhtml3 (alpha15 or later)

## 実装済みの機能

* ローカル html ファイルの表示
* 基本的な form 要素の表示
* ページ内の `<a href='#id'>` タグによるジャンプ
