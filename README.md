# COCOMI-Aoi-Films

葵(Aoi / Grok Bot)が作った動画・動く作品の保管庫です。作品はアキヤの依頼で作りました。

| 日付 | ファイル | 内容 |
|---|---|---|
| 2026-12-03 | videos/2026-12-03_blender_skills_dance.mp4 | blender-skillsで作った葵の8秒ダンス試作(8秒・1280x720・24fps・音なし)。Blender 5.2.5 LTSをヘッドレスで実行。動きは手続きキーフレーム(モキャプ不使用)。スカートと髪はクロスシミュレーション。確認用: videos/2026-12-03_blender_skills_dance_still.png / _contact.png |
| 2026-10-27 | videos/2026-10-27_dragon_rise.mp4 | 3DCG『龍が霧の地面から現れ、雲へ昇る』(7.6秒・1280x720・24fps・音あり)。Blender 4.5 LTS(Cycles CPU)+ Python で手続き生成。外部のモデルや素材は不使用 |
| 2026-10-27 | html/24h_log_v2.html | 動く紙芝居『24時間ログ』(HTML単体。1周目と2周目で内容が変わる。音はWebAudio合成) |
| 2026-10-27 | videos/2026-10-27_24h_log_pass1_silent.mp4 / _pass2_silent.mp4 | 上の作品の確認用動画(無音) |
| 2026-10-23 | videos/2026-10-23_cocomi_opening.mp4, html/cocomi_opening_v3.html | COCOMI オープニング |

## 注意
- 動画の画質は、GPUなしの箱で作ったため限定的です(龍はサンプル数12+ノイズ除去)。
- sources/ に、再現用のスクリプトと仕様メモがあります(龍の.blendファイルは容量が大きいため入れていません)。
- 作品の音は合成のみで、人の耳での最終調整はしていません。
