# S-LiNK 2.0

**OSや機器の違いを越えて、センサーやモーターを活用するための共通通信規格です。**  
**A common communication standard for using sensors and motors across different operating systems and devices.**

[S-LiNK 公式サイト / Official website](https://s-link.education/)

## 日本語

S-LiNKは、教育用フィジカルコンピューティングにおいて、メーカーの異なる機器とソフトウェアを共通の通信方式で接続するための規格です。ハードウェアとソフトウェアの選択肢を広げ、教育現場での利用や教材開発を容易にすることを目指しています。

### 公開資料

現在の文書の版: **0.5（DRAFT、2026-12-24）**。版の一覧は[Releases](https://github.com/s-link/s-link-spec/releases)をご覧ください。

| ファイル | 内容 |
|---|---|
| [S-LiNK 2.0 規格書](S-LiNK2.0/S-LiNK2.0-規格書.md) | S-LiNKの通信部分を実装するための仕様 |
| [S-LiNK 2.0 機能表](S-LiNK2.0/S-LiNK2.0-機能表.md) | 各機能の番号、単位、データ形式、動作 |
| [規格書・機能表 DRAFT PDF](S-LiNK2.0/S-LiNK2.0-規格書・機能表.pdf) | 2文書をまとめた閲覧用PDF。生成元の版を記載 |
| [テストベクタ](S-LiNK2.0/test-vectors.json) | 符号化とやりとりのバイト列の例（参考）。実装の確認に使えます |
| [AGENTS.md](AGENTS.md) | AIエージェント向けの案内（読む順番、まちがえやすい点、確認の方法） |

### ライブラリ

| リポジトリ | 内容 | ライセンス |
|---|---|---|
| [s-link/s-link-js](https://github.com/s-link/s-link-js) | ホスト側のJavaScriptライブラリ。ブラウザーからWeb MIDIでS-LiNK 2.0の機器を読み書きします | Apache License 2.0 |

ライブラリが対象とする文書の版は、各リポジトリのREADMEに記載します。

### S-LiNK対応について

S-LiNK対応は、実装された機能について共通の通信仕様に従うことを意味します。すべてのS-LiNK対応ソフトウェアが、すべての対応デバイスで動作することを保証するものではありません。ソフトウェアや教材の提供者は、対応するデバイスを指定できます。

### ライセンス

このリポジトリの内容（規格書、機能表、PDF）は、[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/deed.ja)で公開します。商用・非商用を問わず、複製・改変・再配布できます。出典表示は義務ではありませんが、歓迎します。詳しくは[LICENSE](LICENSE)をご覧ください。

S-LiNKを利用するライブラリ（JavaScript、Pythonなど）は、このリポジトリとは別に公開します（上の「ライブラリ」）。それぞれのライセンスは、各リポジトリに記載します。

CC0は、商標権および特許権を許諾の対象としていません。

### 名称・ロゴについて

製品やソフトウェアがこの規格に対応していることを説明するために、「S-LiNK」の名称を用いることは自由です。許可は必要ありません。

S-LiNKのロゴ、および認証を示すマークは、上記のライセンスの対象ではありません。ロゴは検査・承認を受けた製品のみ使用できるようにする予定です。利用条件は別途定めます。

### 提案・報告

誤記、仕様の不明点、実装上の問題、改善の提案は、Issueで受け付けます。通信仕様の変更は、既存の対応製品やソフトウェアとの互換性への影響を確認したうえで判断します。詳しくは[CONTRIBUTING.md](CONTRIBUTING.md)をご覧ください。

### 運営

S-LiNKは、株式会社ティーファブワークスがAkaDakoの開発過程で考案しました。現在、仕様の公開と管理は同社が行っています。今後、複数のメーカーや教育関係者が参加する運営体制への移行を予定しており、決まり次第このリポジトリで案内します。

---

## English

S-LiNK is a communication standard intended to connect educational physical-computing devices and software from different manufacturers through a common protocol. It aims to broaden hardware and software choices and make classroom use and educational content development easier.

### Published documents

Current document revision: **0.5 (DRAFT, 2026-12-24)**. See [Releases](https://github.com/s-link/s-link-spec/releases) for all revisions.

| File | Description |
|---|---|
| [S-LiNK 2.0 Specification](S-LiNK2.0/S-LiNK2.0-規格書.md) | Protocol specification for implementing S-LiNK communications |
| [S-LiNK 2.0 Function Table](S-LiNK2.0/S-LiNK2.0-機能表.md) | Function identifiers, units, data formats, and behavior |
| [Specification and Function Table, DRAFT PDF](S-LiNK2.0/S-LiNK2.0-規格書・機能表.pdf) | Both documents combined for reading. The source revision is noted inside |
| [Test vectors](S-LiNK2.0/test-vectors.json) | Example byte sequences for encodings and exchanges (informative), for checking an implementation |
| [AGENTS.md](AGENTS.md) | Guide for AI agents: reading order, common mistakes, and how to check an implementation |

### Libraries

| Repository | Description | License |
|---|---|---|
| [s-link/s-link-js](https://github.com/s-link/s-link-js) | Host-side JavaScript library. Reads and writes S-LiNK 2.0 devices from a browser over Web MIDI | Apache License 2.0 |

Each repository's README states which document version the library targets.

### What S-LiNK compatibility means

S-LiNK compatibility means following the common communication specification for the functions implemented by a device. It does **not** guarantee that every S-LiNK-compatible application will work with every S-LiNK-compatible device. Software and educational content providers may specify which devices they support.

### License

The contents of this repository (the specification, the function table, and the PDF) are published under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). Copying, modification, and redistribution are permitted, including for commercial purposes. Attribution is appreciated but not required. See [LICENSE](LICENSE) for details.

Libraries that use S-LiNK (JavaScript, Python, and others) are published in separate repositories (see "Libraries" above). Each repository states its own license.

CC0 does not grant trademark or patent rights.

### Name and logo

You may use the name "S-LiNK" to state that a product or software supports this specification. No permission is required.

The S-LiNK logo and certification marks are not covered by the license above. We plan to allow use of the logo only on products that have passed inspection and approval. Terms for their use will be provided separately.

### Proposals and reports

Typos, unclear points in the specification, implementation issues, and improvement proposals are welcome through Issues. Changes to the communication specification are decided after reviewing their impact on compatibility with existing devices and software. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Governance

S-LiNK was designed by TFabWorks during the development of AkaDako. TFabWorks currently publishes and maintains the specification. A transition to a governance structure with multiple manufacturers and education stakeholders is planned, and will be announced in this repository once decided.
