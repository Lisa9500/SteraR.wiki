## RStudioの起動<br>

　RStudioを起動し，Stera_Rのプログラムを実行する．<br>

<img src="https://user-images.githubusercontent.com/21374896/164957293-e12b9c0e-886b-4515-8be2-ba93f54e759d.png" alt="画像名" widh="480" height="360"><br>

　右上画面の「Environment」タブをクリックし，タブの下に並ぶ「Import Dataset」をクリックし，プルダウンメニューから「From Text (base)」を選ぶ．「Select File to Import」で“QGIS”からプラグイン“UPrep Edit 2R”で出力したCSVファイル「buildjson.csv」を指定する．「Import Dataset」のダイアログでは，「Encoding」がAutomatic，「Separator」がComma，「Decimal」がPeriod，「Quote」がDouble(")となっていることを確認する．「Import」ボタンをクリックする．<br>

<img src="https://user-images.githubusercontent.com/21374896/164957799-b74bb282-25e2-4509-8f44-895e5377334f.png" alt="画像名" widh="480" height="360"><br>

　「Tools」メニューの「Global Options」を選択する．「Options」ダイアログの「General」パネルにある「Default working directory」で出力ファイルの保存先を指定する．デフォルトでは「ドキュメントライブラリ」となっている．C:¥dataに変更する．<br>

<img src="https://user-images.githubusercontent.com/21374896/164957927-cc0c2617-78d2-4281-a39a-add541c59251.png" alt="画像名" widh="480" height="360"><br>

　Stera_Rを読み込む．「File」メニューの「Open File」を選択する．「Open File」ダイアログで`Stera_R_ver2-22.R`を読み込む．<br>

<img src="https://user-images.githubusercontent.com/21374896/164958144-16166128-dc00-4834-a6b2-5d2c15502c39.png" alt="画像名" widh="480" height="360"><br>

　プログラムStera_R_ver2-22.Rのタブ下右側の「Source」をクリックする．「ファイルを選択」のダイアログで「buildjson.csv」指定し，Openボタンを押す．<br>

<img src="https://user-images.githubusercontent.com/21374896/164958337-b9c39f15-eee7-4dbe-a69e-5e0aafeb3cd4.png" alt="画像名" widh="480" height="360"><br>

　計算が終了しファイル出力が完了すると，「Default working directory」にfileoutput.daeという名前のファイルが出力されている．<br>
