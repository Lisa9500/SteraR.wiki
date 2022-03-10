Welcome to the SteraR wiki!
# 概要
　国土地理院が公開している基盤地図情報を基データとして，オープンソースのGISソフトウェア”QGIS”と，フリーの3DCGソフトウェア”SketchUp”を用いて，３次元都市モデルを制作する．

- 建物モデル  
　基盤地図情報の「建築物」データを用いて，２次元の平面形状を３次元に立体化する．  
- 地形モデル  
　基盤地図情報の「数値標高モデル」を用いて，TIN（triangulated irregular network）モデルを制作する．

### 出力ファイル形式
　このプログラムの出力形式である「COLLADA」は，“SketchUp”で読み込み（インポート）可能な「daeファイル」のフォーマットである．  

### 傾斜屋根モデル
　このプログラムでは，建物属性（名前，階数，建物用途，屋根形状，屋根に関する各種データ）を設定することにより，傾斜屋根建物をモデリングする．  
　傾斜屋根モデルについては，屋根タイプ（切妻，寄棟，入母屋，片流れ，町家・長屋）ごとに出力する．建物属性は，”QGIS”で編集する．  

## 基盤地図情報のダウンロード
　インターネット・ブラウザで，国土地理院の「基盤地図情報　ダウンロードサービス」サイト(https://www.gsi.go.jp/kiban/index.html) にアクセスする．  

![image](https://user-images.githubusercontent.com/21374896/157604803-f90a3daf-ecc1-4f1d-b5f6-d4626338fc3b.png)  

　ログインする．初めて利用する場合は，新規登録が必要である．IDとパスワードを入力するとアンケートの画面に変わる．それぞれの利用目的をチェックして次に進む．  

![image](https://user-images.githubusercontent.com/21374896/157607337-c9a4571c-31df-48b9-94da-a8e2297474e6.png)  

![image](https://user-images.githubusercontent.com/21374896/157607383-a08b79a6-4761-4b20-9085-e6e138921655.png)  

　ダウンロードファイル形式を選択する画面では，まず「基本項目」を選択する．

![image](https://user-images.githubusercontent.com/21374896/157605521-cb49f682-2386-43fb-aaaf-8a58eef4d8b3.png)  

　日本地図を選択する地域を拡大表示して，対象のメッシュをクリックして選択する．  

![image](https://user-images.githubusercontent.com/21374896/157606308-a18044b6-4205-476f-b9c9-6de169e07587.png)  

![image](https://user-images.githubusercontent.com/21374896/157606356-ce920f1e-6cbd-4841-846c-a9523bc48a3c.png)  

![image](https://user-images.githubusercontent.com/21374896/157606396-d5c181b7-4862-42c4-8cad-cddadb4b24a4.png)  

　続いて，「DEM」のタブをクリックして表示を切り替え，同様にメッシュをクリックして選択する．  

![image](https://user-images.githubusercontent.com/21374896/157606623-9f169915-b44d-4345-8362-873196dd3980.png)  

![image](https://user-images.githubusercontent.com/21374896/157606660-624a8c23-d6ad-483a-a504-248a6e3057db.png)  

　「ダウンロードファイル確認へ」のボタンをクリックすると，ダウンロードファイルリストが表示される．「全てチェック」ボタンをクリックし，「まとめてダウンロード」ボタンをクリックする．  

![image](https://user-images.githubusercontent.com/21374896/157607086-c8b4dece-d165-47d1-aa98-e84669b87084.png)  

　ダウンロードフォルダに「PackDLMap」という圧縮されたフォルダが保存される．  

## Shapeファイルへの変換方法
　基盤地図ビューアをダウンロードするため，ダウンロードファイル形式を選択する画面に戻り，「符号化規則、ファイル仕様書、表示ソフトウェア等」をクリックする．  

![image](https://user-images.githubusercontent.com/21374896/157609465-966bb588-5d06-44d1-b3e3-c61d0b07788e.png)  

![image](https://user-images.githubusercontent.com/21374896/157609508-24d6cea7-82eb-4f90-bb15-33e14bacfff3.png)  

![image](https://user-images.githubusercontent.com/21374896/157609853-bae51283-bf91-4bbf-8451-65c430a7bfd8.png)

　画面をスクロールすると下の方に表示ソフトウェアとある．「基盤地図情報ビューア」をクリックする．  

![image](https://user-images.githubusercontent.com/21374896/157610118-ca232254-0d0d-4b51-854d-d9867097bb27.png)  

　ダウンロードフォルダに「FGDV」という圧縮されたフォルダが保存される．このフォルダをダブルクリックする．「FGDV」という圧縮されていないフォルダがある．これを任意の場所（ドキュメントライブラリなど）にドラッグもしくはコピー＆ペーストする．基盤地図情報等をダウンロードした「PackDLMap」という圧縮されたフォルダも，任意の場所に移動しておく．  

![image](https://user-images.githubusercontent.com/21374896/157610318-35e9d3ff-0d66-459a-965e-4ab7a594c074.png)  

　「FGDV」フォルダを開く．“FGDV”というソフトウェアがある．これをダブルクリックする．すると“基盤地図情報ビューア”が立ち上がる．  

![image](https://user-images.githubusercontent.com/21374896/157610544-de83ec32-3861-46ae-9acc-a11d8a2243f3.png)  

　基盤地図情報の画面に，ダウンロードした「PackDLMap」をドラッグアンドドロップする．すると，全てのデータが表示される．  

![image](https://user-images.githubusercontent.com/21374896/157610906-8f433010-eced-4ae0-bf60-43c6e88f135c.png)

