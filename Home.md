![viewed in fontforge](https://github.com/dummy-index/9segment/raw/master/screenshots/9seg02.png)

7セグに右下がりの斜線を2本足して9セグにしてみるテスト。
ターゲットはASCII+Greek(ISO8859-7というよりSymbol)+ISO8859-1+Mathematical(可能な範囲で)+IPA(最低限英語用は揃えたい)+…

頭がもげそうなAとか90度横倒しになったαとかνとか、ひと通り「9セグではどうしようもない」というところまで煮詰めた上で更なるエレメント拡張を考えるつもり。とは言ってもCyrillicをコンプするのはあきらめる。

可能字形総数2^9=512通りに対して現在の異なりグリフ数約190個（SPACE含む、エレメントに基づいていないピリオド等やアクセント付き等除く）。ASCIIとSymbolの0x20～0x7eは揃った。

## 問題点
* /と\が根本的に無理。→階段形の出番がしばらくなさそうなのでこちらに割り当てた。→と思ったらKOPPAと衝突。
* πとの区別のためにnが小さくなってしまった。むしろSMALL CAPITAL Nにしてしまおうか。→πをτと同じ逃がし方で変更。
* Xが無理な字形になっている。
* xが無理な字形になっている。xとχ（これは仕方がないが）とψが同じ字形になってしまっている。→yに使っていた字形をxに振り直した。
* ∃と区別するには3の字形をいじる必要あり。
* 現状のIは許容可能なのだろうか？
* 各セグメントをバーにするか六角形にするか微調整するか、とか考えるとセグメント形状と真理値表に分けてフォントは自動生成したいなあ、→実施。
* 美しくないZ→7セグの斜線が途切れたZに変更。
* gがSに見えてしまう。→セグメント形状を見直して右上のつながりを良くしたがまだ足りない。
* eとgとSのサイズ感が全部一緒。→まずeを小振り字形に変更。

## 関連項目
[Nine-segment display - Wikipedia, the free encyclopedia](http://en.wikipedia.org/wiki/Nine-segment_display)

[Universal Numeric Segmented Display - arXiv.org](http://arxiv.org/ftp/arxiv/papers/1009/1009.4977.pdf)

[にしき的フォント - TYPVS LITTERARVM NISICIAE](http://hwm3.gyao.ne.jp/shiroi-niwatori/nishiki-teki.htm)

[Angry Kitchen Appliances: Creates small images](http://www.mitt-eget.com/displays/)
