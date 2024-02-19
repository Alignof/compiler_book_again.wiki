「はじめに」と「機械語とアセンブラ」を読む．

## はじめに
懐かしい．ここの部分は何回読んでも7kHzくらいでうなずいてしまう．  
ここのワクワク感が compiler book の「名著」たる一因だと思う．

> オリジナルの言語をデザインして実装するのは、言語のデザインセンスを磨くという意味ではよいのですが、落とし穴もあります。
> 実装が面倒なところは、言語仕様でそれを避けることにより実装しないで済ませてしまうことができるのです。
> 言語仕様が標準として与えられているCのような言語ではそうはいきません。その縛りは学習という意味ではわりとよいものだと思います。

この落とし穴をどれだけ避けられるかが2周目の勝負どころだな．

## 本書の想定する開発環境
> macOSはLinuxとアセンブリのソースレベルでかなり互換性がありますが、完全互換ではありません（具体的には「スタティックリンク」という機能がサポートされていません）。

ここらへん全然調べられてないな．調べるか．  
https://forums.developer.apple.com/forums/thread/706419  
[https://stackoverflow.com/questions/844819/how-to-static-link-on-os-x](https://stackoverflow.com/questions/844819/how-to-static-link-on-os-x)  
うーん色々調べてみると macOS では static link を公式にはサポートしていないらしい[^1]．mac なんて使ってことなかったから知らんかった．  
こうなると気になるのが理由だが……  
全てのプログラムがカーネルにアクセスするために libSystem というフレームワークをリンクする必要があってそのレイヤでバイナリの
互換性を確保しているっぽいな．  
うーんでもそれってコンパイラにスタティック・リンクのオプションを用意しない理由にはならない気がするけどもう眠いから寝て明日考える．

[^1]: https://forums.developer.apple.com/forums/thread/706419

〜翌日〜  
どんぴしゃりな情報が見つからんな．
良いことが書いて有りそうな公式のリンクが全部死んでいる．apple の奴め．  
https://developer.apple.com/library/archive/qa/qa1118/_index.html
> A: Before discussing this issue, it's important to be clear about terminology:
> - A static library is a library of code that can be linked into a binary that will, eventually, be dynamically linked to the system libraries and frameworks.
> - A statically linked binary is one that does not import system libraries and frameworks dynamically, but instead makes direct system calls into the kernel.
> 
> Apple fully supports static libraries; if you want to create one, just start with the appropriate Xcode project or target template.
Apple does not support statically linked binaries on Mac OS X. 
> A statically linked binary assumes binary compatibility at the kernel system call interface, and we do not make any guarantees on that front. Rather, we strive to ensure binary compatibility in each dynamically linked system library and framework.
> If your project absolutely must create a statically linked binary, you can get the Csu (C startup) module from [Darwin](http://www.opensource.apple.com/) and try building crt0.o for yourself. Obviously, we won't support such an endeavor.

これは良さそう．  
- `static library`: 最終的にシステムライブラリやフレームワークと動的リンクされるバイナリにリンクできるライブラリ．  
- `statically linked library`: システムライブラリやフレームワークをインポートしないでカーネルに直接システムコールをするバイナリ．  

apple は `static library` の方は公式にサポートしているそう．
「システムコールレベルの互換性を維持するために，カーネルに触れる部分のシステムライブラリを公式がメンテしていてそれとバイナリをリンクすることで常に動くものが作られているから」というのが`statically linked library`を公式がサポートしていない理由かな．  
確かにこのモデルだと静的リンクしたバイナリの動作は保証しかねるな．  
ちなみにどうしても静的リンクをやりたい場合は`Csu`モジュールを使うことでどうにかできるらしい（渋いっぽいけど）．

> [!NOTE]
> **動的リンクと動的ロードの違い**  
> あんまり上とは関係ないけど忘れていたのでもう一度調べ直す．  
> - `動的リンク`→ プログラムを起動させるときに（**OS が**）ライブラリを見つけて結合する方法．  
> - `動的ロード`→ プログラムが起動したあと（**アプリケーションが**）使いたいタイミングでオブジェクトファイルを `dlopen` でメモリにロードする．  
> 
> 動的リンクはプログラムの実行開始直後に行われるが，動的ロードはアプリケーションが任意のタイミングで行う．
> 
> -Ref-  
> https://t-keita.hatenadiary.jp/entry/2022/05/17/010803  
> https://aimek-developer.blogspot.com/2019/03/2.html  

## 機械語とアセンブラ
流石にここは知っていることばかりだ．  
[HCCC](https://github.com/Alignof/Human_C_Compiler_Contest) での経験が生きてきますね．  

Itanium（アイテニアム）や IA-64，Yamhill の話だけ調べ直した．  
https://www.itmedia.co.jp/news/articles/2206/22/news044_3.html  
天下の Intel 様が32 bit アーキテクチャから 64 bit アーキテクチャへの移行という大舞台でこれだけ大コケしたのだから，
皆さんさぞ大変だったんでしょうねという感じだが，ライバルの AMD が居なかったどうなってたんだこれ．AMD が居たからこうなったってわけではなさそうだし．  
サーバ向けは2004年くらいに64 bitアーキテクチャへの移行があってコンシューマ向けは2009年の Win7 あたりかららしい．割と最近．