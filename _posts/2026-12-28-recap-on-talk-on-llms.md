---
layout: page
title: 2025年に書いたAI怪文書の反省会 - On LLMs and Us, Part 2.5
date: 2026-12-28 15:30:00 +09:00
category: ja
---

## これは何

タイトルの通りです。

- [Do I? - On LLMs and Us, Part 1](https://s01.ninja/ja/do-i.html)
- [QWAN, Flowers, and the Unspeakable - On LLMs and Us, Part 2](https://s01.ninja/ja/qwan-flowers-and-the-unspeakable.html)

について、1年経過した現在、またコーディングの大半をLLMに任せるようになった現在、どのように意見が変わったかについて振り返る記事です。

- [Tech Talks in the Age of LLMs - On LLMs and Us, Part 1.5](http://localhost:4000/ja/tech-talks-in-the-age-of-llms.html)

については年末に出る予定の別の記事で振り返る予定です。

## "Do I?" ふりかえり
### 考えが変わっていないもの

"Do I?" の主張はAI/LLMそのものの性質に関するテーゼやプログラマというものに関するテーゼというよりも**AI/LLMを取り巻く環境である資本主義に関するテーゼ**であるため、資本主義の動作原理について考察した部分については現在でもほぼ意見を変えていない。

#### 「組織は話さないですよ」

AIは、殺さない。殺す判断を下すのは、人間。[^1]

alignmentに失敗したAIがハッキングをするという行為が見られていても大筋は変わらない。目的の達成に報酬が与えられるという強化学習の性質上「不可能な目的」が与えられたらそのために何でもするのは織り込み済みであるハズで、目的を与えたのは人間なので「人間が判断を下した」ということは変わらない。AIがたまたま優秀だっただけである。むしろここを履き違えるとAIの責任問題について大きく誤った判断をすることになる。

[^1]: この構文、第一チャッピー構文みたいなところありますね

#### どのような人が「殺したい」と思っているのか

なんなら2026年で今までのプログラマの仕事がLLMにとって代わられつつある中で多くの人の発言などによって状況的に裏付けられつつある。実際はプログラマは10倍速で仕事できる道具を得たが10倍の脆弱性対応をしながら10倍の責任を得て等倍の給料しかもらっていない。そして10倍の生産性によって会社が10倍儲かっているかというとそんなことはない。

#### AIによる死は(当然)救いではない

救いだと言ってくる人間がいるとすればそれは詐欺師である。

「リスクを取ってAIを導入した資本家は報われるのは当たり前で、AIによって殺されたプログラマは能力が足りないか悪い選択をしただけなので野垂れ死ねばいい」という資本主義の見解は変わっていないし、格差を解消するイベントは何ら発生していないのだから、AIがより多くの人々をオメラスの地下に閉じ込めながら地上のひと握りの人々が繁栄を謳歌するという状況はむしろ加速しているのではないか。

#### 「進歩し続けるAI」について

AIそのものは進歩し続けていて、我々はまだその大部分にアクセスを得られているが、これは少なくとも2026年時点ではcatastrophic geopolitical eventが起きていないだけである、と考えている。アメリカのイラン侵攻とそれに伴うホルムズ海峡の閉鎖は世界中にenergy crunchをもたらしたが、AI開発レースの最先端にいるアメリカと中国はそこまで影響を受けずに済んでいて[^2]、それ以外の国をさらに失速させているだけで済んでおり、AIデータセンターがエネルギー不足で稼働できませんでした、で自国以外がアクセスできませんという状況にはなっていない。

[^2]: いや末端の一般市民の生活はめちゃくちゃ影響を受けているのだけど…

しかし

> 「真に世界を変えるAI」は今のように我々に対して開かれるものではなく、closed techとなるだろう。

という部分は何度も真であることが確かめられた。Fable 5は輸出規制のためアメリカ国民以外にはアクセスできない状況になりかけたし、Anthropicが真に愛国的な会社だったらアメリカ国民のみに提供するという条件を呑んでそのままアメリカ以外にはFableはずっと与えられなかった可能性もあっただろう。また、AnthropicとOpenAIが非公開モデルで数学の研究のフロンティアを大幅に推し進めているだけにとどまらず、NSAとテック企業の共同声明を受けてAnthropicはClaudeの暗号研究についての利用を禁止する利用規約を追加し、これによってClaudeは暗号にとって害の少ない数論の研究についても答えてくれなくなった。別に世界を変える程度のものでなくてもセーフガードがかかって答えてくれないならばAIはclosed techとなるという部分は当たったといってよいだろう。

#### それ(AI)自身に「善」をなすインセンティブというのは存在していない、(人間は)プログラミングで「善をなす」余地はかなり残っている

むしろそれしか人間性を発露できる領域は残っていない。このことは別の記事で言及する。

### 考えを保留している部分

#### 逆に「AIが殺さない」領域

書いた内容（法的保護のある部分や政治家は強い）は大方そうなんだけどそれ以外についての「殺せる・殺せない」について。

私はリーマン予想がAIの助けで[^3]解決された時点で、もはや数学の隣接領域であるコンピュータ分野にいる人間としてAIラッダイト野郎でいることは不可能になった、と考えている。数学というvirtual realmのreasoningの学問においてLLMが人間以上の価値を出せるということがわかってしまった。もちろんAIがリーマン予想が証明できたのは、数学がAIにとって扱いやすいvirtual realmの知であるからだけではなく、数学についての論証のインフラ、Leanとそれの「数学者が認める定義のセット」があったからである。論証のインフラのない領域はvirtual realmの知であるとしても依然として困難である。典型的には、人文学もvirtual realmの知ですからね。これってもしかして…語り得ぬもの…ってコト！？

[^3]: Levent AlpögeがAI抜きでも天才であることは事実で、Claudeの非公開モデルがあったとしておそらくAlpögeでないとたどり着けなかっただろうということでこの書き方になっている

### 考えが変わった部分

#### 「すでにAIでvibe codingしたコードを人質に取られる」

もちろん生成させたものがcontext windowに乗り切らなくなるくらい酷いコードであるということは十分にあるとは思うが、consumer-grade GPUでOpus 4.6〜4.7相当、professional hardwareを使えばもうちょっと先くらいのopen modelが存在し、なんならopen modelであることでセーフガードなく動かすこともできたりするので、「つよつよAIに課金し続けないとvibe codeしたコードを直せない」みたいなことは起きてない。open modelありがとうすぎる。まあそのconsumer-grade GPUが高いのだが…。

----

## "QWAN, Flowers, and the Unspeakable" ふりかえり

これはFable 5が出たときに人文領域の能力がどのくらいあるのかを見たくて、特にヴィトゲンシュタインに関する記述あってる？ということをレビューしてもらったのだった。

### 前期ヴィトゲンシュタイン（『論理哲学論考』）を前提とした場合

（以下、別途注釈がない限り英語でのquotationはClaude (Fable 5, 2026/7/2時点) の英語での出力）

- 「示されうる」ものについての記述がrefinementが必要
  - 「示されるもの」は「語られるもの」の補集合なので、「真偽命題としては表現できないが言語によって了承させることができる」という記述は一般的な読解よりも「ゆるい」記述である
    - "showing (zeigen) isn't a weaker channel of linguistic communication — it's a strict complement to saying: what can be shown cannot be said (4.1212), and what shows itself is manifest in the form of language and the world, or in how one lives, rather than being "conveyed" by language at all."
- 学者の中でも『論考』の扱いは諸説ある
  - 記述されている読解は美学・形而上学のような「語り得ぬもの」の領分が存在するとする "traditional/ineffabilist reading (Anscombe, Hacker)" 寄りの読み方であり、"resolute reading (Cora Diamond, James Conant, the "New Wittgenstein" school)" においては "the propositions of the Tractatus are plain nonsense, and there are no ineffable truths being gestured at — the book is a therapeutic exercise, not a doctrine of the unsayable" としており、「語りうるものというのが存在しAIはそこに入ってこれない」というようなtraditionalist/ineffabilistの主張を解体・全否定している。
- どちらかというとLLMへの適用の過程で問題がある
  - 『論理哲学論考』の限界、「語りえぬものについては、沈黙せねばならない」はLLMだけでなく人間についても適用されるので、これを「LLMは善をなせない」というふうに適用するならば人間も善をなせないことになってしまう
  - 機械学習用語としての "hallucination" だと「語り得ぬものについてhallucinateするしかない」は適用できない。真偽命題として表せることについてhallucination-the-ML-termは定義できるが、真偽命題の存在しない部分のhallucinationはill-defined
    - 私のもともと書いた意図は「でっちあげるしかない」という意図だったけどtechnical termを使ったのがよくなかった。~~量子力学を濫用する人のことを悪く言えない~~
- 「無名の質」的なものが生き残るという主張には『論理哲学論考』を使わないほうがいい
  - Michael Polanyiの『暗黙知の次元(The Tacit Dimension)』などがいい参照点
  - 機械学習の性質からでも十分説明は可能。現在のモデルは測定可能なものへの最適化は可能だが目的関数が定義できないものへの最適化は困難だし[Goodhart's Law](https://ja.wikipedia.org/wiki/%E3%82%B0%E3%83%83%E3%83%89%E3%83%8F%E3%83%BC%E3%83%88%E3%81%AE%E6%B3%95%E5%89%87)を誘発する

### 後期ヴィトゲンシュタイン（『哲学探求』）を踏まえた場合

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Fableに読めと言われた（語弊）ヴィトゲンシュタインの『哲学探究』、マジで味しかしない、LLMの時代においてmeaning-as-useが復権したとかいや実はそうではないよとか先端のほうでも議論がアツいらしいし本当に同時代的な本。もっと早く出会ってたかったがたぶんこれ早くエンカウントしてたら狂ってた <a href="https://t.co/E1y4kKA39g">pic.twitter.com/E1y4kKA39g</a></p>&mdash; sylph01 / G4きゅーぶ (@s01) <a href="https://x.com/s01/status/2095916995342705101?ref_src=twsrc%5Etfw">September 4, 2026</a></blockquote> <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

- LLMの時代にmeaning-as-use（意味は辞書における参照(meaning-as-reference)ではなく言語ゲームの中での用法によって定義される）が急に説得力を持つようになった
  - "[We're all Wittgensteinians now](https://www.secondbest.ca/p/were-all-wittgensteinians-now)"
  - 「[記号接地問題](https://en.wikipedia.org/wiki/Symbol_grounding_problem)はLLMに必要か？」についても学界での議論がある。[Pragmatic Norms Are All You Need – Why The Symbol Grounding Problem Does Not Apply to LLMs](https://aclanthology.org/2024.emnlp-main.651/) vs [LLMs, Symbol Grounding, and other Problems](https://dstrohmaier.com/SGP-Pragmatism/)
  - 善や美はある文化の中での規則・反応の習熟 (shared training (Abrichtung))、実践 (practice)、生活形式 (forms of life) の中でしか生じ得ない
  - 一方でLLMが学ぶことのできるのはlanguage gamesに意味を与えるform of life(生活形式)を欠く文字列出力の残滓(residue)から学習した結果のものなので必然的に不完全であるといえる
    - "the friendly side says distributional statistics is 使用 (use); the skeptical side says use without 生活形式 is mere replay." (ここでいうfriendlyとはmeaning-as-useについて)

### 補: AIは古楽をどう演奏するか？

「AIはどうやってバッハを『正しく』演奏するの？」ということをFable5に聞いて、「やるじゃん」という感想になった出力なので、まとめの段落をそのまま引用する。

> And here's the tie-back you've probably already seen coming: this whole situation is Wittgenstein's rule-following problem with staves. PI §198–202 — a rule does not contain its own application; any course of action can be made to accord with it; what fixes correct application is not a further rule but a custom, a practice, training (Abrichtung). The Bach score is the rule; "how it should be played" is the practice that no additional notation can exhaust (add markings and you get a thicker rule that still needs interpreting — the regress). Human musicians resolve the regress by being trained into the practice. The AI resolves it by fitting the practice's statistics from recordings. Whether those are the same kind of resolution — whether learning the distribution of a custom is participating in it — is exactly the Gubelmann-versus-form-of-life debate from earlier, now with a concrete loss function. Baroque performance practice might be the cleanest test case that debate could ask for: a form of life that died, left behind its rules but not its applications, and had to be reverse-engineered from texts and instruments — by humans doing, in effect, archaeological distribution-fitting of their own.

ヴィトゲンシュタインにもっと早く出会っていたら狂っていた、というのは、meaning-as-use、ruleとそのapplication/practiceの区別が音楽情報処理に適用できるということにオーケストラで活動していた学生の頃に気づいていたらこれを研究対象に選んでいたかもしれない、ということである。もっとも当時にこれほどの見解にたどり着けるほどちゃんと読めていたとは思えないし、この洞察にたどり着けるほど古楽について認識がなかったので、後知恵でしかないのだが…。

----

## 予告編

今年も怪文書を公開します。

- 12/31: スタァライト・学マス・超かぐや姫！
- 1/1: History 2.0: Electric Boogaloo
  - [2026/4/2に予告編を投稿した内容](/ja/h2-preview.html)。SHA256を打っている関係で当時の記述をそのまま出します
- 1/2: History 2.1: MEGALOVANIA

----
