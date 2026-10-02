# AviUtl のスクリプトを使う

> この手順書の画面と文言は **Sashimono Edit 0.1.0** で撮りました 版が上がって画面が違うときは、その版で変わった所です

AviUtl のアニメーション効果（`.anm` `.anm2` など）を置き場へ置き、クリップにエフェクトとして積みます 動かない所があれば互換性レポートで確かめます
[手順書の一覧](手順書)

## 1. 置き場を開いてスクリプトを置く

〔互換〕→〔スクリプトフォルダを開く〕を押すと、`%APPDATA%\Sashimono\scripts` がエクスプローラーで開きます ここへスクリプトのファイル（共通処理の `.mod2` などがあれば一緒に）を置きます

![〔スクリプトフォルダを開く〕と〔スクリプトを読み直す〕](https://raw.githubusercontent.com/wiki/kagemorikosame/sashimono-edit/images/script-menu.png)

AviUtl2 が入っていれば、`%PROGRAMDATA%\aviutl2\Script` も自動で見に行きます そちらにある物はコピーしなくても使えます

手元に何も無いときは、画像と同じ見本を作って試せます メモ帳で次の中身を書き、置き場へ `見本のゆらゆら.anm2` という名前で、文字コードを UTF-8 にして保存します

```lua
@ゆらゆら
--track0:振れ幅,0,500,40,1
--track1:速さ,0.1,10,2,0.1
--check0:横に揺れる,0
local swing = math.sin(obj.time * obj.track1 * 2 * math.pi) * obj.track0
if obj.check0 == 1 then
    obj.ox = obj.ox + swing
else
    obj.oy = obj.oy + swing
end
```

## 2. 読み直す

置いたら〔互換〕→〔スクリプトを読み直す〕を押します ソフトを起動し直しても読まれます

## 3. エフェクトとして積む

1. スクリプトを掛けたいクリップをタイムラインで選びます（試すなら〔オブジェクト〕→〔テキストを追加〕（Ctrl+T）で置いたテキストで構いません）
2. 右の設定パネルの下の〔エフェクトを追加…〕を押します
3. 種類ごとの一覧から選びます `.anm2` は「アニメーション効果」の下に、`@` の後ろの名前（見本なら「ゆらゆら」）で並びます

![〔エフェクトを追加…〕からスクリプトを選ぶ](https://raw.githubusercontent.com/wiki/kagemorikosame/sashimono-edit/images/script-add.png)

積むと、スクリプトの先頭の `--track` `--check` の行から、設定欄が組み上がります 見本なら「振れ幅」「速さ」のスライダーと「横に揺れる」の印です Space で再生すると、文字が上下に揺れます

![スクリプトの設定欄](https://raw.githubusercontent.com/kagemorikosame/sashimono-edit/main/docs/aviutl.png)

設定欄はソフトのエフェクトと同じで、◆ でキーフレームを打てます

## 4. 互換性レポートを見る

思ったとおりに動かないときは、〔互換〕→〔互換性レポート…〕を開きます スクリプトが使おうとして、まだ Sashimono Edit に無かった物が、呼ばれた回数の多い順に並びます

![互換性レポート](https://raw.githubusercontent.com/kagemorikosame/sashimono-edit/main/docs/compat-report.png)

- 一番上に要約（例 「未実装 API 2 種」）と、読み込んだスクリプトの数・探索先が出ます
- 足りない物があっても落ちずに、その所だけ飛ばして描きます
- 〔内容をコピー〕で報告に貼れる形に写せます 送り方は [困ったとき](手順書-困ったとき)

DLL に処理を切り出したスクリプトは、[設定](設定)の「AviUtl2 のスクリプトモジュール（DLL）を読み込む」が入っているときだけ動きます（既定は入）

## 次に読む

- [重い素材を軽く扱う](手順書-重い素材を軽く扱う)
- 動く範囲と安全のための決まりは [テンプレート](テンプレート)と [README](https://github.com/kagemorikosame/sashimono-edit#aviutl-互換)
