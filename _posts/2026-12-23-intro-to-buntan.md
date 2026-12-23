---
layout: page
title: R9700向けのcitriのforkを作った
date: 2026-12-23 19:00:00 +09:00
category: ja
---

## これは何

[kazuhoさん](https://x.com/kazuho)がAMD GPU向けのQwen4/Muse Glimmer推論エンジンの[citri](https://github.com/kazuho/citri)を作っていたので、IETFに行く前にRadeon AI PRO R9700を買っていたことを思い出し[^1]、中性子星より重いｴｲｱｰｽを上げてこれ用のportを作ることにした。なおﾌﾘｷﾞﾝ令和8年なので作るとはAIに生成させることである。s01氏はLLMそのものの動作原理の知識は「行列計算の化け物である」という以上の知識はない（＝モデルファイルがどういうものでどういう原理で実行されているかの知識はない）ので完全にvibe codedかつmeat proxyである[^2]。ちょうどいいタイミングでOpus 5.6が発表されたので[^3]それを試す意図もあった。あと最近はClaudeが暗号のことをやってくれなくなったのでそのうちUncensored/Abliteratedなやつが必要になるであろうという意図もある。

本記事は速報版です。すぐに情報がstaleになると思います。

## モノ

- [sylph01/buntan-qwen4](https://github.com/sylph01/buntan-qwen4)
  - 特に [rdna4-0.1.4 branch](https://github.com/sylph01/buntan-qwen4/tree/rdna4-0.1.4)
    - 派生元は [gdexkarma/citron](https://github.com/gdexkarma/citron)
- [sylph01/buntan-museglimmer15](https://github.com/sylph01/buntan-museglimmer15)
  - 特に [rdna4 branch](https://github.com/sylph01/buntan-museglimmer15/tree/rdna4)
    - 派生元は [tamayanaohito/citri-museglimmer15-rx7900xtx](https://github.com/tamayanaohito/citri-museglimmer15-rx7900xtx)

[シトロン](https://ja.wikipedia.org/wiki/%E3%82%B7%E3%83%88%E3%83%AD%E3%83%B3)はミカン科の植物で、レモンの近縁種である。でcitriはcitrusの複数形なので、16GB VRAM向けのcitronに対して、32GB VRAMならでかいミカン科だろう、ということで文旦にした。英語でpomeloって名付けるよりも語感がよかったのでbuntan。

愛媛県に住んでいたら柑橘の名前はまあまあ思いつくと思いますが（？？？）、そうではない一般の方向けに、いい感じの柑橘類を探したいと思ったら[10 FACTORYさんの「みかんの家系図」](https://10-mikan.com/knowhow/mikan_no_kakeizu/)や[のま果樹園さんの「みかん大辞典」](https://www.kajuen.co.jp/introduction/)が参考になるかと思います。

もともとcitriはRadeon RX 7900 XTX向けに作られており、ということはRDNA3向けなので、RDNA4で動作するようにポーティングをし、その上で見つかったチューニングできるところを足した、という感じです。自分の持ってるボード向けに勝手にポーティングをしてくれ、というのも接ぎ木をして品種改良をする柑橘類みたいでいいですね。

## 動作

### 共通

- Ubuntuの場合の必要なパッケージは `build-essential cmake git git-lfs unzip pipx mesa-vulkan-drivers vulkan-tools libvulkan-dev glslc spirv-tools spirv-headers libssl-dev libyaml-dev libffi-dev zlib1g-dev` らしい。
  - だいたいRuby入れるためのものっぽい
- Rubyは3.2以降。
- 執筆時点では0.1.4が最新。 `gem install citri -v 0.1.4`
- それぞれモデルのダウンロードはされているものとする。

### Qwen4版

Qwen4用forkの該当branchで `git submodule update --init` → `rake` 後、

```
citri -I lib -e Qwen4/RX7900XTX --listen -m ~/models/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-GGUF/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf --draft ~/models/Qwen4-35B-A3B-DFlash2-BF16-GGUF/Qwen4-35B-A3B-DFlash2-BF16.gguf --disable-vision
```

上記の前提は以下です:

- `~/models/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-GGUF/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf` に `GSQ-RCO-IQ3_XXS` のQwen4がダウンロードされていて、00001-of-00002.gguf がある
- drafterが `~/models/Qwen4-35B-A3B-DFlash2-BF16-GGUF/Qwen4-35B-A3B-DFlash2-BF16.gguf` にダウンロードされている
  - これは `GSQ-RCO-Q4_K_S` 版でも同じものが使える
- visionを使わない

これをするとlocalhostのport 8080にLlama Chatが立ち上がります。

動作を確認したquantizationは [ISTA-DASLab版](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) の `GSQ-RCO-IQ3_XXS` と `GSQ-RCO-Q4_K_S` があります。abliterated/uncensored版はまだ試していません。

### Muse Glimmer版

同様にMuse Glimmer用forkの該当branchで `git submodule update --init` → `rake` 後、

```
citri -I lib -e MuseGlimmer15/RX7900XTX --listen -m ~/models/Muse-Glimmer-1.5-30B-INT4-Q4_K-GGUF/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --draft ~/models/Muse-Glimmer-1.5-30B-INT4-Q4_K-GGUF/dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --disable-vision
```

前提は

- モデル本体が `~/models/Muse-Glimmer-1.5-30B-INT4-Q4_K-GGUF/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`
- drafterが `~/models/Muse-Glimmer-1.5-30B-INT4-Q4_K-GGUF/dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`
- visionなし

同様にlocalhostのport 8080にLlama Chatが立ち上がります。

動作を確認したquantizationには [meta-models本家のINT4版GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)、[Unsloth版UD-Q4_K_XLのGGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)、[AtomicChat版UncensoredのQ4_K_MのGGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF)がありますが、Uncensored版はprefill kernelがint8じゃなくFP16である関係で速度が少々落ちるそうです。最近はabliterated/uncensoredモデルにバックドアが入ってたりすることもあるらしいのでご利用は計画的に[^4]。

## おわりに

Rubyはいいぞ。地元のLLMはいいぞ。

## 追記: セットアップに関するおまけ

- boardを変更する前に電源が足りるかどうか調べておきましょう
  - beforeが5070 Tiだったのでほぼ同程度のpower draw。R9700は300W使う
- 私はもともとRyzenを使っていたのでRyzenのiGPUが `amdgpu` ドライバを使っていたのでNVIDIA系GPUからのboard swapでデスクトップ環境から追い出される心配がなかった
- Kubuntu 26.04のカーネルはRDNA4・gfx1201をもともとサポートしていたので特にドライバのインストールが必要なかった
  - こうやって見るとLinuxで動かすだけならAMD系のほうが摩擦が少ない。Linusが"NVIDIA, f\*\*k you!"って言ったのもわかる気がする。~~私もNVIDIA株が急落してまあまあダメージ食ったのでf\*\*k~~
- 一方でNVIDIA向けでビルドしていたOllamaとかはCUDA前提で入っていたりするので入れ直しになる
- 今の画面出力はオンボードのHDMIから出している。これはVRAMを可能な限り多くLLMに割り当てるため。なのでデュアルディスプレイにしてたりする場合に注意が必要
  - BIOSに入ってDisplay PriorityをInternal GraphicにしたらiGPUを使ってくれるようになったが、そうならない場合もあるとのこと


----

[^1]: 一度キャンセルされて注文しなおしたせいでAmazonの出荷がめちゃくちゃ遅くなって松山を出る当日に届いたのでめちゃくちゃ肝が冷えた
[^2]: ただしこの文章は肉の温かみのあるタイピングで書かれています
[^3]: 作業開始したタイミングでは5.6の前日だったので5.5で始めた
[^4]: サンドボックス環境などを用意してやるのがよいとされています。私もuncensored版を~~悪用~~実用するのはまだやっていない
