# lightkonomi

ハードウェアデコーダーやブラウザを除いた [KonomiTV](https://github.com/tsukumijima/KonomiTV) の Docker イメージをつくるのです

## 使用しているものについて

- [KonomiTV](https://github.com/tsukumijima/KonomiTV) (MIT License)  
  Copyright (c) 2021-2026 tsukumi  
  いろいろな場所とデバイスでテレビと録画を快適に見れる、モダンな Web ベースのソフトウェア

## KonomiTVへの作文

<details>
  <summary>はずかしいです…</summary>
私はKonomiTVのことを素晴らしいと思っています。技術とデザインの両方の面で、良いものを作られていると思っています。
ある日ツイッター＝Xを見ていると、MPEG-2をブラウザで再生する機能が追加されたことを投稿していました。[投稿へのリンク](https://x.com/TVRemotePlus/status/2092728812048195970?s=20)
「念願の」と書いている通り、これはすごいことで、サーバーでエンコードをしなくて良いのです。

私が使っているサーバーは前のメインPCです。CPUはCore i7-4790です。Haswellおじさんです。
Intel QSVは使えない。GPUは内蔵グラフィックスしかない。ハードウェアエンコーダーが使えない。
私にはソフトウェアエンコーダーしか使えないみたいで、FFmpegでCPUファンをウィンウィンうならせてテレビを見ます。

サーバーではほとんどDockerを使っているので、KonomiTVもDockerで入れるわけですが、HWエンコーダーがいらないです。
ツイッター＝ｘで投稿もしないのでブラウザもいらないです。
ということで考えたのが [shiminiku/konomi](https://github.com/shiminiku/konomi) です。

2026/08/27 23:30 つづく
</details>
