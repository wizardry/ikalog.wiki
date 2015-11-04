##タイトル：
* イカログ： Splatoon 勝率計算機

##URL:
* 未定

##大きい機能・画面
* 入力
* 閲覧
* 設定
* 情報

##入力
* 基本設定
	* ウデマエ
		* 設定しない
		* C-～S+
	* ルール
		* 設定しない
		* ナワバリ
		* エリア
		* ヤグラ
		* ホコ
	* ステージ（http://wikiwiki.jp/splatoon2ch/?%A5%B9%A5%C6%A1%BC%A5%B8）
		* 設定しない
		* デカライン高架下
		* シオノメ油田
		* Bバスパーク
		* ハコフグ倉庫
		* アロワナモール
		* ホッケふ頭
		* モズク農園
		* ネギトロ炭鉱
		* タチウオパーキング
		* モンガラキャンプ場
		* ヒラメが丘団地
		* マサバ海峡大橋
	* ブキ（http://wikiwiki.jp/splatoon2ch/?%A5%D6%A5%AD）
		* 設定しない
		* ～
	* commentテンプレート
* 毎回入力するもの
	* Kill
		* num
			* 簡易キーボード（数値）
			* input
	* Death
		* num
			* 簡易キーボード（数値）
			* input
	* ステージ(radio or select)
		* 2択or全ステ
	* 勝敗（radio）
		* ノックアウト勝ち
		* ノックアウト負け
		* タイムアップ勝ち
		* タイムアップ負け
	* Comment
		* textarea
		* ブキ
		* select
*簡易ログ

##閲覧
* 期間
	* すべて
	* 過去n戦
	* 過去n日
* ウデマエ
* ステージ
* ルール
* ログ
	* 編集
* 表示
	* k/d .avg
	* k/d　比
	* 勝率
		* ノックアウト win/lose
		* タイムアップ win/lose
* グラフ
	* 比較
		* 日
		* 週
		* 月
		* ステージ別
		* ルール別


##設定
* エクスポート/インポート
* デリート
* ユーザーID発行
* ログインユーザー
##情報
* 使い方
* 注意

##Model
* userModel
	* id
	* name
* scoreModel
	* id
	* kill
	* death
	* rule
	* stage
	* result
	* weapon
	* udemae
	* comment
	* userid
	* date
* settingModel
	* xxxxx
	* xxxxx
	* xxxxx
	* xxxxx

###master
* weapon（server）
* stage（server）

##デザイン
* 入力は集中力を保たせるために寒色青ベース
* 閲覧は穏やかに見れるよう緑ベース

* カラースキーム http://paletton.com/
* blue
	* base     #2e4272
	* darkest  #030d27
	* dark     #10214d
	* light    #5c6d97
	* lightest #9faac5

* green
	* base     #277455
	* darkest  #002818
	* dark     #084e32
	* light    #569a7e
	* lightest #9cc7b5

