# AGENTS.md

AI エージェント（コーディングエージェントなど）が、このリポジトリを読んで S-LiNK 2.0 を扱うための案内です。人が読んでもかまいません。
A guide for AI agents working with S-LiNK 2.0 from this repository. English follows the Japanese section.

## 日本語

### このリポジトリにあるもの

S-LiNK 2.0 は、ホスト（PC やタブレットのソフトウェア）が、教育用の計測制御機器のセンサー値を読み、出力を動かすための通信規格です。このリポジトリは規格の文書だけを置いています。ライブラリやファームウェアは、別のリポジトリにあります。

| ファイル | 内容 | 位置づけ |
|---|---|---|
| `S-LiNK2.0/S-LiNK2.0-規格書.md` | メッセージ形式と通信手順 | 正本 |
| `S-LiNK2.0/S-LiNK2.0-機能表.md` | 機能番号、単位、値の形式 | 正本 |
| `S-LiNK2.0/test-vectors.json` | 符号化とやりとりのバイト列の例 | 参考。正本と食いちがう場合は正本に従う |
| `S-LiNK2.0/S-LiNK2.0-規格書・機能表.pdf` | 閲覧用の PDF | 生成物 |

文書は日本語です。現在の文書の版と状態（DRAFT かどうか）は、規格書の冒頭の表にあります。DRAFT の間は、版が上がるとコマンド番号や形式が変わることがあります。実装するときは、どの版にもとづいたかを記録してください。

### S-LiNK が合う場合、合わない場合

次の事実から判断してください。

- 搬送は USB-MIDI 1.0 の System Exclusive だけです。シリアル通信、Bluetooth、ネットワークでの送り方は定めていません。
- 通信はリクエストとレスポンスの組です。ホストが `READ` で値を 1 つずつ読み、`WRITE` で出力を動かします。
- デバイスからの通知（`INPUT_EVENT`）は、ボタンなどの 2 値の入力の変化だけです。温度や加速度などの数値を、デバイスから定期的に送る仕組みはありません。
- 1 つのメッセージのペイロードは 66 byte までです。
- 1 台のデバイスを同時に操作するホストは 1 つです。複数のホストの調停は定めていません。
- ホストが 2 秒間リクエストを送らないと、デバイスは出力を解放します。出力を保つホストは、1 秒以内ごとにリクエストを送ります。
- 文書と機能表は CC0 1.0 です。ロゴと認証のマークは対象外です（`README.md`）。

### すでにあるライブラリ

ホスト側を JavaScript で作るなら、メッセージの組み立てを自分で書く前に、次のライブラリが使えるかを見てください。

- [s-link/s-link-js](https://github.com/s-link/s-link-js)：ブラウザーから Web MIDI で S-LiNK 2.0 の機器を読み書きするライブラリです。ライセンスは Apache License 2.0 です（この規格書の CC0 とは別です）。

ライブラリは、規格書より前の版を対象にしていることがあります。対象の版は、ライブラリの README で確かめてください。ライブラリのふるまいと規格書が食いちがう場合は、規格書に従います。デバイス側のファームウェアや、ほかの言語のホストを作る場合は、下の順番で規格書を読んでください。

### 実装するときの読む順番

1. 規格書の附属書 A（接続から最初の値を読むまで）。全体の流れが分かります。
2. 規格書の 4 章（メッセージ形式、データ型、受信手順）。
3. 規格書の 5.1〜5.3（コマンドの一覧、必須と任意、共通のフィールド）。すべてのデバイスに必須なのは `HELLO`・`CAPABILITY`・`ERROR` です。ほかは、デバイスが持つ機能で決まります（5.1.2）。
4. 使うコマンドの節（`READ` は 5.16、`WRITE` は 5.18 など）と、機能表の該当する行。
5. 規格書の 5.14（エラー。判定の順番は 5.14.2）、7 章（割り当て先の状態）、8 章（通信が途絶えたとき）。
6. 規格書の 9 章（要求事項と推奨事項の一覧）。実装の点検表として使えます。

### まちがえやすい点

- **整数は 7 bit ずつ、下位から先に送ります。** 符号付きの型は 2 の補数です（4.3）。`test-vectors.json` の `encoding` で確かめられます。
- **`payload_length` は、符号化した後のペイロードの byte 数です。** System Real Time（`F8` など）が SysEx の途中に入ることがあり、これは長さに数えません（4.4）。
- **値の指数は、機能表ではなく `CAPABILITY` の応答で決まります。** 機能表の「指数（例）」「値域」「分解能」の列は例です。チャンネルごとの `exponent` を使ってください（5.8、6.2）。
- **`(function_id, port)` の組で指定します。** 使える組は `CAPABILITY` が返したものだけです。`port` の番号はデバイスごとに違います。
- **デバイスは、起動後に `CAPABILITY(index=0)` へ正常に応答するまで、`READ` や `WRITE` に `ERROR(DEVICE_RESET)` を返します。** ホストはこのエラーを受けたら、`HELLO` からやり直します（5.14.2、附属書 A）。
- **`HELLO` は、デバイスの出力や通知登録の状態を変えません**（5.4）。
- **`WRITE` の値は、範囲を外れたら `ERROR(BAD_REQUEST)` です。** 範囲内に丸めて受け付けてはいけません（5.18）。
- **ホストは MIDI ポートを名前で絞りこみません。** すべてのポートに `HELLO` を送り、応答で見分けます（5.4、附属書 A）。

### してはいけないこと

- 機能表に無い機能に、空いている番号を勝手に割り当てないでください。機器独自の機能には、非公式の番号 `0x3E00`–`0x3EFF` を使い、ホストは `MODEL_ID` で機種を確かめてから解釈します（6.4）。
- Manufacturer ID `00 40 08` は、この規格に準拠する S-LiNK メッセージにだけ使ってください（4.1）。独自形式のメッセージには使えません。
- 規格書に書かれていないふるまいを、推測で「規格どおり」として実装しないでください。決まっていない点は、実装のメモに「推測」と書き、Issue で知らせてください（`CONTRIBUTING.md`）。

### 実装を確かめる

`S-LiNK2.0/test-vectors.json` を使います。

- `encoding`: データ型ごとの、値とバイト列の組。
- `spec_examples`、`receiving`、`usb_midi_packets`: 規格書に載っている例。
- `session`: 例の機器 1 台に、順番にリクエストを送ったときのやりとり。デバイスを実装するなら、`session.device` のチャンネルを持たせて、各 `request` に同じ `response` を返すかを見ます。ホストを実装するなら、同じ `request` を作れるか、`response` を正しく読めるかを見ます。

ベクタに無い場面（通知、`PENDING`、チャンネルの利用状況、通信途絶）は、規格書の本文で確かめてください。

### このリポジトリを編集するとき

- 正本は Markdown です。PDF と `test-vectors.json` は生成物なので、手で直しません。
- `README.md` と `CONTRIBUTING.md` は日本語と英語の併記です。片方を直したら、もう片方も直します。
- 名称の表記は「S-LiNK」です。
- 通信の仕様を変える提案には、既存の対応製品・ライブラリ・教材への影響を書きます（`CONTRIBUTING.md`）。

---

## English

### What is in this repository

S-LiNK 2.0 is a communication standard that lets a host (software on a PC or tablet) read sensor values from, and drive outputs on, educational measurement and control devices. This repository holds the specification documents only. Libraries and firmware live in separate repositories.

| File | Contents | Status |
|---|---|---|
| `S-LiNK2.0/S-LiNK2.0-規格書.md` | Specification: message format and procedures | Authoritative |
| `S-LiNK2.0/S-LiNK2.0-機能表.md` | Function table: function numbers, units, value formats | Authoritative |
| `S-LiNK2.0/test-vectors.json` | Example byte sequences for encodings and exchanges | Informative. The authoritative files win if they disagree |
| `S-LiNK2.0/S-LiNK2.0-規格書・機能表.pdf` | PDF for reading | Generated |

The documents are written in Japanese. The current document revision and status (DRAFT or not) are in the table at the top of the specification. While the status is DRAFT, command numbers and formats can change between revisions. Record which revision an implementation is based on.

### When S-LiNK fits and when it does not

Decide from these facts.

- The only transport is System Exclusive over USB-MIDI 1.0. Serial, Bluetooth and network transports are not defined.
- Communication is request and response. The host reads one value at a time with `READ` and drives outputs with `WRITE`.
- Device-initiated notifications (`INPUT_EVENT`) cover changes of two-state inputs such as buttons only. There is no mechanism for a device to send numeric values such as temperature or acceleration periodically.
- A message payload is at most 66 bytes.
- One host operates a device at a time. Arbitration between hosts is not defined.
- A device releases its outputs when the host sends no request for 2 seconds. A host that keeps an output active sends a request at least once per second.
- The documents and the function table are CC0 1.0. The logo and certification marks are not covered (`README.md`).

### Existing library

If you are writing a host in JavaScript, check whether this library fits before you build messages by hand.

- [s-link/s-link-js](https://github.com/s-link/s-link-js): a library that reads and writes S-LiNK 2.0 devices from a browser over Web MIDI. It is licensed under the Apache License 2.0 (separate from the CC0 of this specification).

A library may target an earlier version of the specification. Check its README for the version it targets. Where the library's behaviour and the specification differ, follow the specification. For device firmware, or a host in another language, read the specification in the order below.

### Reading order for implementers

1. Annex A of the specification (附属書 A: from connection to the first value). It shows the whole flow.
2. Clause 4 (message format, data types, receiving procedure).
3. Clauses 5.1 to 5.3 (command list, mandatory and optional commands, common fields). `HELLO`, `CAPABILITY` and `ERROR` are mandatory for every device. The rest depends on what the device offers (5.1.2).
4. The clauses of the commands you use (`READ` is 5.16, `WRITE` is 5.18, and so on) and the matching rows of the function table.
5. Clause 5.14 (errors; the decision order is in 5.14.2), clause 7 (port state) and clause 8 (loss of communication).
6. Clause 9 (the list of requirements and recommendations). It works as an implementation checklist.

### Common mistakes

- **Integers are sent 7 bits at a time, least significant group first.** Signed types use two's complement (4.3). Check against `encoding` in `test-vectors.json`.
- **`payload_length` is the number of payload bytes after encoding.** System Real Time bytes (`F8` and others) can appear inside a SysEx message and are not counted (4.4).
- **The exponent of a value comes from the `CAPABILITY` response, not from the function table.** The exponent, range and resolution columns of the function table are examples. Use the `exponent` of each channel (5.8, 6.2).
- **A channel is addressed by the pair `(function_id, port)`.** Only pairs returned by `CAPABILITY` are valid. Port numbers differ from device to device.
- **After start-up, a device answers `READ` and `WRITE` with `ERROR(DEVICE_RESET)` until it has answered `CAPABILITY(index=0)` successfully.** A host that receives this error starts again from `HELLO` (5.14.2, Annex A).
- **`HELLO` does not change the outputs or subscriptions of a device** (5.4).
- **An out-of-range `WRITE` value gets `ERROR(BAD_REQUEST)`.** Do not clamp or round it into range and accept it (5.18).
- **A host does not filter MIDI ports by name.** It sends `HELLO` on every port and identifies devices by the responses (5.4, Annex A).

### Do not

- Do not assign an unused number to a function that is missing from the function table. Device-specific functions use the unofficial range `0x3E00`–`0x3EFF`, and a host interprets them only after checking the model with `MODEL_ID` (6.4).
- Use the Manufacturer ID `00 40 08` only for S-LiNK messages that conform to this specification (4.1). It is not for messages in another format.
- Do not implement behaviour that the specification does not state and present it as conforming. Mark such points as assumptions in your notes and report them as an Issue (`CONTRIBUTING.md`).

### Checking an implementation

Use `S-LiNK2.0/test-vectors.json`.

- `encoding`: values and their bytes for each data type.
- `spec_examples`, `receiving`, `usb_midi_packets`: the examples printed in the specification.
- `session`: exchanges with one example device, in order. For a device implementation, give it the channels in `session.device` and check that each `request` gets the same `response`. For a host implementation, check that it builds the same `request` and reads each `response` correctly.

Situations the vectors do not cover (notifications, `PENDING`, channel status, loss of communication) must be checked against the specification text.

### Editing this repository

- The Markdown files are authoritative. The PDF and `test-vectors.json` are generated; do not edit them by hand.
- `README.md` and `CONTRIBUTING.md` are bilingual. Change both languages together.
- The name is spelled "S-LiNK".
- A proposal that changes the communication specification states its impact on existing products, libraries and teaching materials (`CONTRIBUTING.md`).
