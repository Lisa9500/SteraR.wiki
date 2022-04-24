## QGISのインストール<br>

　インターネット・ブラウザで，QGISのダウンロードサイト(https://qgis.org/ja/site/forusers/download.html) にアクセスする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162599447-fb5cb6ae-dd24-4ad3-bf72-effa5eb89f9c.png" alt="画像名" widh="480" height="360"><br>

　「全てのリリース」タブをクリックする．そして，「以前の QGIS のリリースも利用可能です」の「こちら」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162599463-8ddc8321-8d04-421c-9dc3-0f9764035092.png" alt="画像名" widh="480" height="360"><br>

　表示されるリストから，「QGIS-OSGeo4W-2.18.28-2-Setup-x86_64.exe」を選択する．（注．Windows10，64ビットを前提に説明している．32ビットの場合やiOSの場合は，それぞれに応じたインストーラーを選択する．）<br>

<img src="https://user-images.githubusercontent.com/21374896/162599642-10b87cdf-1bae-431e-8a5a-24276d88faa4.png" alt="画像名" widh="480" height="360"><br>

　QGISへのデータ読み込みが完了する．<br>
　ダウンロードしたインストーラーをダブルクリックして，インストールする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162600827-8cf6d3aa-c138-43b5-97a0-67f5a1c7f2ad.png" alt="画像名" widh="360" height="240"><br>

　「同意する」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162600912-33e263a4-97dc-41ad-a156-767d102fcc86.png" alt="画像名" widh="360" height="240"><br>

　「次へ」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162600945-f89f1471-d28e-4bf6-a217-d655d1831e79.png" alt="画像名" widh="360" height="240"><br>

　「インストール」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162600966-ccf33bbf-d27f-4726-a109-daeebfc4f1fc.png" alt="画像名" widh="360" height="240"><br>

<img src="https://user-images.githubusercontent.com/21374896/162601024-91f322e5-6d63-4653-a2af-6a68fcbc8cdc.png" alt="画像名" widh="360" height="240"><br>

　「完了」をクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/162601055-7f090006-766b-463d-93ea-a61fd3d82309.png" alt="画像名" widh="360" height="240"><br>

## QGISへのShapeファイル読み込み<br>

　"QGIS Desktop 2.18.28"を起動する<br>

<img src="https://user-images.githubusercontent.com/21374896/162601187-584f714a-1b88-476f-8cd5-4f36ffc8a27d.png" alt="画像名" widh="480" height="360"><br>

　「レイヤ」メニューの「レイヤの追加」－「ベクタレイヤの追加」を選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/162601236-bcdebe94-9db3-4377-aad0-c6bac5a7a883.png" alt="画像名" widh="240" height="180"><br>

　「ブラウズ」ボタンをクリックし，表示されるダイアログの右下のボタンをクリックして，プルダウンメニューから「ESRI Shapefiles」を選択する．<br>
　ダウンロードした基盤地図情報のデータをShapeファイルに変換したフォルダーから，「建築物」，「道路縁」．「道路構成線」，「標高メッシュ」をCtrlキーを押しながら選択する．

<img src="https://user-images.githubusercontent.com/21374896/164868190-e2b60e43-c267-4296-89c9-3caf58d493c2.png" alt="画像名" widh="240" height="180"><br>

　「開く」ボタンをクリックする．さらに，「開く」ボタンをクリックする．QGISの画面にデータが表示される．<br>

<img src="https://user-images.githubusercontent.com/21374896/164868531-a4a575a3-0c22-4e75-b9a3-83aabeaf0226.png" alt="画像名" widh="480" height="360"><br>

　左下のレイヤパネルで標高メッシュを選択して右クリックし，プロパティを選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/164870068-773a9d65-35de-4caf-be1d-06fea0dbca2a.png" alt="画像名" widh="360" height="240"><br>

　レイヤプロパティでスタイルタブをクリックする．大きさを0.05程度に変更する．適用ボタンをクリックし，OKボタンを押す．<br>

<img src="https://user-images.githubusercontent.com/21374896/164870861-1d53b426-e95e-4cf2-9f88-fd9d1c4659b4.png" alt="画像名" widh="480" height="360"><br>

　QGISへのデータ読み込みが完了する．<br>