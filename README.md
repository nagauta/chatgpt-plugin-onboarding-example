# ChatGPTプラグイン導線の最小example

自分のWebページから、ChatGPTデスクトップにプラグインを追加して試してもらうまでの最小例です。
MCPサーバーは使わず、スキル1つだけのプラグインを配布します。題材は「会議のメモを決まった形の議事録に整える」です。

デモ: <https://nagauta.github.io/chatgpt-plugin-onboarding-example/web/>

## 構成

```text
.agents/plugins/marketplace.json   配布元(マーケットプレイス)の定義
plugins/meeting-minutes/
  plugin.json                      プラグインのマニフェスト
  skills/format-minutes/SKILL.md   スキル本体
web/index.html                     「ChatGPTに追加」「試す」を置いたページ
```

## 仕組み

1. **ChatGPTに追加**: 導入用のプロンプトが入った新しいチャットを `codex://new?mode=codex&prompt=...` で開きます。同じプロンプトをコピーして、自分でチャットに貼ることもできます。
2. 利用者が送信すると、ChatGPTが次の2つを実行します。実行前に許可を求められることがあります。

   ```bash
   codex plugin marketplace add <owner>/<repo>       # 配布元を登録
   codex plugin add <plugin>@<marketplace>           # プラグインを追加
   ```

3. **試す**: プラグインのメンションとサンプルのメモが入った新しいチャットを開きます。

どちらのリンクも入力欄に文を入れるだけで、送信はしません。

`mode=codex` は、アプリのCodex側で開くための指定です。公式ドキュメントには載っておらず、ChatGPTデスクトップ 26.1212.42035 のコードで確認したものなので、今後使えなくなる可能性があります。

プラグインの追加画面を直接開く `codex://plugins/install/<plugin>?marketplace=<marketplace>` もありますが、登録済みの配布元にしか使えません。初めての人にも使えるように、この例では登録から頼めるプロンプトを使っています。

## 手元で試す

1. `web/index.html` の `config.source` を、一時的にこのリポジトリの絶対パスに変える
2. ページを開き、「ChatGPTに追加」を押して送信する

   ```bash
   python3 -m http.server 8000 --directory web
   # http://localhost:8000 を開く
   ```

3. ChatGPTデスクトップを再起動し、「試す」を押して送信する

元に戻すには次を実行します。

```bash
codex plugin remove meeting-minutes@plugin-onboarding-example
codex plugin marketplace remove plugin-onboarding-example
```

## 自分のプラグインに置き換える

1. `plugins/` のプラグインを差し替え、`plugin.json` の `name` とフォルダ名を変える
2. `marketplace.json` の `name` と `plugins[]` を合わせる
3. `web/index.html` の `config` を同じ名前に合わせる

## 公式ドキュメント

- [Package your plugin](https://developers.openai.com/plugins/build/plugins)
- [Deep links](https://learn.chatgpt.com/docs/reference/commands.md#deep-links)
