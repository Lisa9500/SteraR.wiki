## GeoJSONファイルの出力<br>

　レイヤパネルで建築物標高を右クリックし，名前を付けて保存するを選択する．<br>
　形式はGeoJSONとする．ブラウズボタンを押し，建築物標高.geojsonとファイル名を付ける．保存先はQGISのファイルが保存されているフォルダーを選択する．<br>
　エンコーディングはUTF-8となる．保存されたファイルを地図に追加するはチェックを外す．<br>
　OKボタンを押す．<br>

<img src="https://user-images.githubusercontent.com/21374896/164951931-2d8f5eb8-806e-4a35-930a-9e385c7bddb9.png" alt="画像名" widh="480" height="360"><br>

## CSVファイルの出力<br>
（以下は，QGISにプラグインUPrep Edit 2Rがインストールされていることを前提としている．）<br>

　プラグインメニューから，UPrep Edit 2Rを選択する．<br>

<img src="https://user-images.githubusercontent.com/21374896/164952121-a0c7e2ec-51e7-49a6-84f8-17169254ab98.png" alt="画像名" widh="160" height="120"><br>

　選択ボタンを押し，開いたダイアログで建築物標高.geojsonを選択し，開くボタンを押す．<br>
　OKボタンを押す．<br>
　C:¥dataフォルダーにbuildjson.csvファイルが作成される．<br>

<img src="https://user-images.githubusercontent.com/21374896/164952272-8e02292f-ed86-4242-82f4-ad20a3fae46b.png" alt="画像名" widh="480" height="360"><br>

　これがRプログラム用の建物データファイルである．<br>