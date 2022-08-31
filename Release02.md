# Company Data Organization



## はじめに

Company上の0項番工数をCSV形式で取得するツールです。

ログインユーザー配下のメンバー限定です。



![design.dio](C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\design.dio.svg)



## システム構築の目的

- リーダー工数管理を行う。
  工数上限基準はあるが、実情がどうなっているか把握できていない。



## システム構築の制限事項

- Companyの仕様変更が発生した場合に不具合が発生する可能性大
- Python開発になるため実行環境による動作保証が不明確



## システム機能要件定義

- Windows10, 11
- インターネット接続

> Pythonインストールは不要見込み(動作未検証)



## システム機能外要件

- TL以上
  Companyで他ユーザーの閲覧権限がある





## 機能概要

### 0項番工数のCSV出力

対象の社員番号×年月×Company認証情報を使い、

日付別のプロジェクトコード、工数、氏名 を取得します。

結果は CSV形式で出力されます。





## 使用方法

### 導入手順

`CompanyDataOrganization.zip`を解凍して、ローカルフォルダ内に設置します。



### 実行方法



GUI, Wizard, CLI の3種類のモードを準備しています。

基本的には `GUI` モードを使用してください。



#### GUIモード

**GUIモードにより、設定画面から操作を行い、処理を実行できます。**



設置したフォルダ直下にある、`start_gui.wsf`を実行します。

各種情報入力後、「SEND」を押すことで処理が実行されます。
<img src="C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607190111216.png" alt="image-20220607190111216" style="zoom:67%;" />





##### 実行中の進行状況

画面中央(上より)に進行状況が表示されます。
![image-20220607185856575](C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607185856575.png)



**より詳細な進行状況を表示するには？**

`start_gui.wsf`ではなく、`start_gui.bat`からアプリケーションを起動してください。





##### 初回以降の実行について

画面右上の `LOAD HISTORY`を押すことで前回の入力情報を復元することができます。







#### 対話形式

**コンソールにて対話(Wizard)形式で処理を実行できます。**



設置したフォルダ直下にある、`start.bat`を実行します。

画面に表示されたメッセージに従って情報を入力すると、処理が実行されます。
![image-20220330195716769](C:\Users\yon2\AppData\Roaming\Typora\typora-user-images\image-20220330195716769.png)



#### CLIモード

**CLIモードにより、コマンド＋引数でコマンド1行で実行できます。**



設置したフォルダ直下にある、`start_CLI.bat`をテキストエディタで開きます。

以下のように引数を編集して、保存→実行をします。

```shell
@echo off

cd /d %~dp0
cd epython

SETLOCAL
    set app_path=%CD%
    set env_path=%app_path%
    set app=%app_path%/main.py

    cd /d %app_path% & python %app% --mode=cli --USER=608409 --PASS=my_password --member=629600,629606 --date=2021,10

ENDLOCAL
```





引数仕様

> usage: main.py [-h] [-M MODE] [-u USER] [-p PASS] [-x] [-m MEMBER] [-d DATE]
>
> Companyデータ整理補助ツール
>
> optional arguments:
> -h, --help            
> 			show this help message and exit
> -M MODE, --mode MODE  
> 			実行モードを選択  cli, gui(他の引数は無視されます)
> -u USER, --USER USER  
> 			認証ユーザーID(例: 608409)
> -p PASS, --PASS PASS  
> 			認証ユーザーPW(例: abcde)   ※env有効時は無効化されます
> -x, --env             
> 			認証ユーザーPWを環境変数OST_PWから取得
> -m MEMBER, --member MEMBER
>          対象ユーザをリストで渡す(例: 608409,608410)
> -d DATE, --date DATE  
> 			対象年月を指定(例: 2022,2)



### 出力結果の確認

設置したフォルダ直下にある、`epython\result`フォルダに出力したCSVが保存されています。



> 今回紹介するのは、**ユーザー別の 0項番工数のExcelグラフ化**となります。
>
> 日付、プロジェクトコード、工数、氏名 データを取得していますので、メンバーの工数管理などにも利用できます。
>
> また、汎用性の高いCSV形式でデータを出力していますので、PowerBIなど各種可視化ツールを利用してデータを描画することもできます。



#### グラフで表示する

設置したフォルダ内の`Report.xlsx`を開く。



##### データソースの設定（初回のみ)



1. `result`シート
2. `クエリ`タブ
3. 編集
   ![image-20220607193921769](C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607193921769.png)
4. `result`クエリ
5. 適用したステップ
6. ソース → 右側の歯車をクリック
   ![image-20220607193047953](C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607193047953.png)
7. 「参照」を押す
8. 設置したフォルダの `epython/result`フォルダを指定 → OK
   ![image-20220607193309137](C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607193309137.png)
9. 画面左上の「閉じて読み込む」をクリック



##### データを取り込む



1. `Result`シート
2. `クエリ`タブ
3. 「更新」

<img src="C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607191009379.png" alt="image-20220607191009379" style="zoom:67%;" />



1. `pivot`シート
2. テーブル内のいずれかのセルを選択
3. `ピボットテーブル分析`タブ
4. 「更新」

<img src="C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607191838249.png" alt="image-20220607191838249" style="zoom: 67%;" />





##### データ描画'(抽出)する

1. `pivot`シート
2. 各種スライサーを設定
3. グラフを見る

↓ 例) 5月度, 0項番一覧

![image-20220607192119332](C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607192119332.png)









## WindowsによってPCが保護されました

<img src="C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607185402546.png" alt="image-20220607185402546" style="zoom:50%;" />





**対策1**

詳細情報 → 実行



**対策2**

ファイルを右クリック→プロパティ→セキュリティ→「許可する」にチェック
<img src="C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\02_Markdown_Doc\Company Data Organization_v2.assets\image-20220607190502834.png" alt="image-20220607190502834" style="zoom: 50%;" />





## 開発環境

### Library

* embeddable python
* create-react-app
* python-eel
* playwright



### dev-start

gui.py の 実行モードを2にして実行

> eel がport: 8888で実行され、port:3000にバインドしに行く
> エラー画面出るが、cra サーバー起動後に解消。

yarn start





### deploy



yarn build

buildフォルダを開発用Pythonのwebフォルダにコピー

gui.py の 実行モードを2→0

python gui.py で実行テスト



配布用Pythonフォルダに各種データをコピー

start_gui.bat で実行テスト



tmp, resultフォルダの中身を削除

zipに圧縮

コピー：`C:\Users\yon2\OneDrive - OUTSOURCING Inc.(株式会社アウトソーシング)\05_SharedDocuments`