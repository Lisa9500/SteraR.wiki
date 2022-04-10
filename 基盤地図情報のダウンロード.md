Welcome to the SteraR wiki!
# 概要<br>
　国土地理院が公開している基盤地図情報を基データとして，オープンソースのGISソフトウェア”QGIS”と，フリーの3DCGソフトウェア”SketchUp”を用いて，３次元都市モデルを制作する．<br>
- 建物モデル<br>
　基盤地図情報の「建築物」データを用いて，２次元の平面形状を３次元に立体化する．<br>
- 地形モデル<br>
　基盤地図情報の「数値標高モデル」を用いて，TIN（triangulated irregular network）モデルを制作する．<br>

### 出力ファイル形式<br>
　このプログラムの出力形式である「COLLADA」は，“SketchUp”で読み込み（インポート）可能な「daeファイル」のフォーマットである．<br>

### 傾斜屋根モデル<br>
　このプログラムでは，建物属性（名前，階数，建物用途，屋根形状，屋根に関する各種データ）を設定することにより，傾斜屋根建物をモデリングする．<br>    
　傾斜屋根モデルについては，屋根タイプ（切妻，寄棟，入母屋，片流れ，町家・長屋）ごとに出力する．建物属性は，”QGIS”で編集する．<br>

## 基盤地図情報のダウンロード<br>
　インターネット・ブラウザで，国土地理院の「基盤地図情報　ダウンロードサービス」サイト(https://www.gsi.go.jp/kiban/index.html) にアクセスする．<br>

<img src="https://user-images.githubusercontent.com/21374896/157604803-f90a3daf-ecc1-4f1d-b5f6-d4626338fc3b.png" alt="画像名" widh="480" height="360"><br>

　ログインする．初めて利用する場合は，新規登録が必要である．IDとパスワードを入力するとアンケートの画面に変わる．それぞれの利用目的をチェックして次に進む．<br>

<img src="https://user-images.githubusercontent.com/21374896/157607337-c9a4571c-31df-48b9-94da-a8e2297474e6.png" alt="画像名" widh="480" height="360"><br>
<img src="https://user-images.githubusercontent.com/21374896/157607383-a08b79a6-4761-4b20-9085-e6e138921655.png" alt="画像名" widh="480" height="360"><br>

　ダウンロードファイル形式を選択する画面では，まず「基本項目」を選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/157605521-cb49f682-2386-43fb-aaaf-8a58eef4d8b3.png" alt="画像名" widh="480" height="360"><br>

　日本地図から選択する地域を拡大表示して，対象のメッシュをクリックして選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/157606308-a18044b6-4205-476f-b9c9-6de169e07587.png" alt="画像名" widh="480" height="360"><br>

<img src="https://user-images.githubusercontent.com/21374896/157606356-ce920f1e-6cbd-4841-846c-a9523bc48a3c.png" alt="画像名" widh="480" height="360"><br>

<img src="https://user-images.githubusercontent.com/21374896/157606396-d5c181b7-4862-42c4-8cad-cddadb4b24a4.png" alt="画像名" widh="480" height="360"><br>

　続いて，「DEM」のタブをクリックして表示を切り替え，同様にメッシュをクリックして選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/157606623-9f169915-b44d-4345-8362-873196dd3980.png" alt="画像名" widh="480" height="360"><br>

<img src="https://user-images.githubusercontent.com/21374896/157606660-624a8c23-d6ad-483a-a504-248a6e3057db.png" alt="画像名" widh="480" height="360"><br>

　「ダウンロードファイル確認へ」のボタンをクリックすると，ダウンロードファイルリストが表示される．「全てチェック」ボタンをクリックし，「まとめてダウンロード」ボタンをクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/157607086-c8b4dece-d165-47d1-aa98-e84669b87084.png" alt="画像名" widh="480" height="360"><br>

　ダウンロードフォルダに「PackDLMap」という圧縮されたフォルダが保存される．<br>

## Shapeファイルへの変換方法<br>
　基盤地図ビューアをダウンロードするため，ダウンロードファイル形式を選択する画面に戻り，「符号化規則、ファイル仕様書、表示ソフトウェア等」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/157609508-24d6cea7-82eb-4f90-bb15-33e14bacfff3.png" alt="画像名" widh="480" height="360"><br>

　画面をスクロールすると下の方に表示ソフトウェアとある．「基盤地図情報ビューア」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/157610118-ca232254-0d0d-4b51-854d-d9867097bb27.png" alt="画像名" widh="480" height="360"><br>

　ダウンロードフォルダに「FGDV」という圧縮されたフォルダが保存される．このフォルダをダブルクリックする．「FGDV」という圧縮されていないフォルダがある．これを任意の場所（ドキュメントライブラリなど）にドラッグもしくはコピー＆ペーストする．基盤地図情報等をダウンロードした「PackDLMap」という圧縮されたフォルダも，任意の場所に移動しておく．<br>

<img src="https://user-images.githubusercontent.com/21374896/157610318-35e9d3ff-0d66-459a-965e-4ab7a594c074.png" alt="画像名" widh="480" height="360"><br>
　「FGDV」フォルダを開く．“FGDV”というソフトウェアがある．これをダブルクリックする．すると「基盤地図情報ビューア」が立ち上がる．<br>

<img src="https://user-images.githubusercontent.com/21374896/157610544-de83ec32-3861-46ae-9acc-a11d8a2243f3.png" alt="画像名" widh="480" height="360"><br>
　基盤地図情報ビューアの画面に，ダウンロードした「PackDLMap」をドラッグアンドドロップする．すると，全てのデータが表示される．<br>

<img src="https://user-images.githubusercontent.com/21374896/157610906-8f433010-eced-4ae0-bf60-43c6e88f135c.png" alt="画像名" widh="480" height="360"><br>

　左上のレイヤーリストの番号を右クリックし，「全て非表示」を選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/157611779-dc2431d7-3ed7-4e29-8ebe-6cd54a97d9fc.png" alt="画像名" widh="480" height="360"><br>
　続いて，レイヤーリストの「建築物」，「道路の構成線」，「道路縁」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162598210-8336d6b4-adaf-4982-8c12-a4b8d12ef11a.png" alt="画像名" widh="480" height="360"><br>

　「エクスポート」メニューの「エクスポート」を選択し，「エクスポート」ダイアログを表示する．<br>
　変換種別は「シェープファイル」に変更し，「変換する要素」の［建築物］，［道路の構成線］，［道路縁］にチェックが入っていることを確認する．さらに，「直角座標系に変換」にチェックを入れ，「（おおむね）現在表示されている要素のみを出力」を選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/162598581-e7605c41-917c-41bc-93eb-95ba4f2c6e30.png" alt="画像名" widh="480" height="360"><br>

　右下のフォルダーアイコンをクリックし，保存先フォルダーを選択する．最後に，「OK」ボタンをクリックする．変換が終了すると，その結果が表示される．<br>

<img src="https://user-images.githubusercontent.com/21374896/162598505-78061f97-844c-4d8a-835e-9fc0e9bdecbd.png" alt="画像名" widh="240" height="180"><br>

