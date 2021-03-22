Git Commit のルールについて解説します。簡単な内容は [.gitmessage](https://github.com/gameusers/node/blob/main/.gitmessage) にも書かれています。
<br><br>

## ルール
1. コミットする前に必ず[フォーマット](https://github.com/gameusers/node/wiki/%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88)を行ってください。
2. コミットメッセージのタイトルの前に決まった絵文字と Prefix をつけてください。
3. メッセージは 3 行が基本ですが、タイトルだけで内容が把握できる場合は 1 行目だけで問題ありません。
4. コミットに対応する適切な Emojis & Prefix がない場合は、絵文字なしの chore: を利用してください。英単語の意味は雑用らしいです。
5. このルールは完成したものではありませんので、ご意見はいつでも受け付けております。例えばライブラリ関連の Emojis & Prefix を細かく分けていますが、運用上不便な場合は考え直します。
<br>

## Emojis & Prefix
🎉  `:tada:Initial Commit` (Prefixなし 最初のコミット)<br>
🐛  `:bug:fix:` A bug fix (バグ修正)<br>
🚑  `:ambulance:hotfix:` Critical hotfix (クリティカルなバグ修正)<br>
✨  `:sparkles:feat:` A new feature (新機能追加)<br>
🔥  `:fire:remove:` Remove code or files. (コードやファイルの削除)<br>
🎨  `:art:style:` Improve structure / format of the code. (コードの意味に影響を及ぼさない変更、フォーマット、インデントの調整やセミコロンの欠落など)<br>
📝  `:memo:docs:` Add or update documentation. (ドキュメントの編集)<br>
♻️  `:recycle:refactor:` Refactor code. (リファクタリング)<br>
⚡️  `:zap:perf:` Improve performance. (パフォーマンスを改善させる)<br>
✅  `:white_check_mark:test:` Add or update tests. (テストの追加や修正)<br>
➕  `:heavy_plus_sign:chore:` Add a dependency. (ライブラリ、依存関係を追加)<br>
➖  `:heavy_minus_sign:chore:` Remove a dependency. (ライブラリ、依存関係を削除)<br>
⬆️  `:arrow_up:chore:` Upgrade dependencies. (ライブラリ、依存関係のアップグレード)<br>
⬇️  `:arrow_down:chore:` Downgrade dependencies. (ライブラリ、依存関係のダウングレード)<br>
📌  `:pushpin:chore:` Pin dependencies to specific versions. (ライブラリ、依存関係を特定バージョンに固定する)<br>
<br>

## フォーマット
:emoji:prefix: Subject

Commit body...

1行目：変更内容の要約（タイトル、概要）<br>
2行目 ：空行<br>
3行目以降：変更した理由（内容、詳細）<br>
<br>


**オプション（遊び要素）**<br>
タイトル（Subject）の最後に絵文字をひとつ書くことができます。<br>
なにかを表現してください（現在の感情、そのコミットへの思いなど）<br>
絵文字は GitHub に対応しているものを利用してください。<br>

https://www.webfx.com/tools/emoji-cheat-sheet/
<br><br>

## メッセージ例
`:art:style:` ファイル全体のフォーマット

Prettierを導入し、すべてのファイルにフォーマットを実行しました。<br><br>


`:heavy_plus_sign:chore:` ライブラリjs-cookieを追加

クッキーを操作するライブラリを追加しました。<br><br>


`:bug:fix:` APIのバグを修正:scream:

ゲームデータを取得する部分のバグを修正しました。<br><br>

## 参考サイト
ルール、絵文字、Prefix を考える際に参考にしたサイトです。

[gitmoji | An emoji guide for your commit messages](https://gitmoji.dev/)<br>
[AngularJS Git Commit Prefix](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#type)<br>
[Atom Git Commit Messages](https://github.com/atom/atom/blob/master/CONTRIBUTING.md#git-commit-messages)