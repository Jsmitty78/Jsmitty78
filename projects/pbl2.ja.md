<p align="right"><a href="pbl2.md">English</a> | <strong>日本語</strong></p>

# PBL 2 · 画像認識を活用した歩行支援

[プロフィールへ](../README.ja.md) · [全プロジェクト](INDEX.ja.md)

**コンピュータービジョン · ハードウェア統合 · 音声ガイド · 立命館大学**

PBL2では、屋内の障害物を検出し、距離を推定して、方向を音声で知らせる歩行器搭載型のプロトタイプをチームで開発しました。画像認識を実機に組み込み、ポスター発表と実機デモで成果を紹介したプロジェクトです。

<a href="../assets/pbl2-team-demo.jpg"><img src="../assets/pbl2-team-demo.jpg" alt="歩行器に搭載したプロトタイプとポスターを使ったPBL2の実機デモ" width="360"></a>

## 取り組んだ課題

一般的な歩行器は身体を支えますが、周囲にある物を利用者に知らせる機能はありません。高齢者が屋内を移動する際に、椅子や机、人などの障害物に気づきやすくするため、カメラと音声フィードバックの活用を検討しました。

## 開発したもの

- **障害物の検出：** YOLO11nを使って屋内の物体を認識。
- **距離の把握：** Intel RealSense深度カメラによるRGB-Dセンシング。
- **方向を伝える音声ガイド：** 障害物の位置を音声で案内。
- **実機への組み込み：** 小型PC、スピーカー、制御用の電子回路などを歩行器に搭載。

発表ポスターでは、リアルタイム動作と、大きな静止物体での良好な検出結果を報告しています。一方で、人などの動く物体や、物体の一部が隠れる場面に課題が見られました。検出の安定性を高めることや、音声案内の重複を減らして分かりやすくすることが、改善の方向性です。

## ポスターと実機デモ

**Computer Vision-Based Obstacle Detection with Audio Navigation Guidance for Assistive Walkers**

**ポスター掲載著者：** Mahiro Ueda · Jake Smith · Bien Cuenca  
**研究室：** Visual Information Engineering Laboratory

<a href="../assets/pbl2-poster-demo.jpg"><img src="../assets/pbl2-poster-demo.jpg" alt="歩行器のプロトタイプとPBL2の研究ポスターを紹介する様子" width="320"></a>

[ポスター写真を拡大して見る](../assets/pbl2-poster-demo.jpg)

## その後の研究とのつながり

PBL2は、カメラを使った移動支援への関心を深める実践的な経験となりました。その後の[Shaky Walker研究](visionpath.ja.md)では、歩行に伴うカメラの揺れがリアルタイムの物体検出に与える影響に取り組んでおり、2027年1月のAROBでの発表が採択されています。
