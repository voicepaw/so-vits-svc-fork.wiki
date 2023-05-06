- Comparing so-vits-svc branches
```shell
git clone https://github.com/svc-develop-team/so-vits-svc.git so-vits-svc-4.0
git clone https://github.com/svc-develop-team/so-vits-svc.git so-vits-svc-4.0-v2
cd so-vits-svc-4.0
git fetch origin 4.0
git checkout 4.0
cd ../so-vits-svc-4.0-v2
git fetch origin 4.0-v2
git checkout 4.0-v2
cd ../
meld so-vits-svc-4.0 so-vits-svc-4.0-v2
```

- What I learned from maintaining this huge repository

<!--
- ユーザーは開発者が思うよりもドキュメントをしっかり読むため、ドキュメントは書きすぎるぐらいがよい。
- ユーザーはやっとの思いでPRを送ってくれるが、`pre-commit`で挫折する。一方でメンテナーは一言も喋る元気がなく、放置する。
- メンテナーは想像以上にアップアップであり、ユーザーが想像するよりもずっと重大な問題や数行で解決できる問題が長い間放置されていたりする。
- バグ駆動開発は可能だが、苦痛である。
- メンションされるとどうしてもやらなければいけない気になってしまう。最後には全通知を無視して解決する。
- バグレポートに対処するよりもPRを作るほうが簡単だが、それをやる気が起きず、放置してしまう。さらにそこに第三のユーザーが親切で美しくない解決策を広め、それが記事やYouTubeの動画にされ、バグを解決したあとも永久に残ってしまう。
- バグに対処しないとユーザーは報告は続けるが、新機能を作らないとユーザーは静かになり、またリポジトリもどんどん静かになる。
- このリポジトリが有名になった理由は初動がよかったためである。（so-vits-svcのREADMEに書いてもらった影響が大きい。）加えて、YouTuberの方の貢献も非常に大きい。（一時期は半分のユーザーがYouTubeの動画から来てくださった。）
- しばらくすると物好きが大小様々なPRを送ってくれたりする。本当にありがたい。ただ、やはり送られてくるPRはだいたい百行が限度である。
- Star数はわりあいと単調増加する。
- スポンサーは来ない。Star数が増えても一円も儲からない。アフェリエイトはありがたいことに一回だけ来た。
- メンテナーは募集したりお願いしたりしても決してこないが、無理やり招待を送るとありがたいことに来てくれる。
- リポジトリをOrganizationに移譲し、メンテナーを（形式上だけでも）増やすと精神的負担が減る。
--!>
