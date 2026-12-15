# JP-NIPs

JP-NIPs は、日本の Nostr クライアント（まずは「のすにゃ」）が使っている独自のイベントの仕様をまとめたものです。書き方は [nostr-protocol/nips](https://github.com/nostr-protocol/nips) に合わせています。本家の NIP ではありません。

> JP-NIPs documents custom Nostr event formats used by Japanese clients (starting with nosnya), written in the style of the official NIPs. They are not official NIPs.

- 番号は `JP-01` のように付けます。本家の NIP 番号とは関係ありません。
- 書かれていることは、のすにゃの実装に合わせています。実装とずれがあるところは、各文書の末尾の「実装メモ」に書いています。

## 一覧

- [JP-01: Drawings（お絵描き）](JP-01.md)
- [JP-02: Drawing Collaboration（コラボ・描き足し）](JP-02.md)
- [JP-03: Songs, Studio Forks and Mixes（曲・スタジオ・ミックス）](JP-03.md)
- [JP-04: Color Palettes（パレット）](JP-04.md)

| 番号 | タイトル | kind | 状態 |
| ---- | -------- | ---- | ---- |
| [JP-01](JP-01.md) | Drawings | `31892` | draft |
| [JP-02](JP-02.md) | Drawing Collaboration | `31892`, `31893` | draft |
| [JP-03](JP-03.md) | Songs, Studio Forks and Mixes | `30078`, `31892` | draft |
| [JP-04](JP-04.md) | Color Palettes | `31899` | draft |

## Event Kinds

| kind    | description          | JP-NIP |
| ------- | -------------------- | ------ |
| `30078` | Song（`d` が `sfx-song/…`。NIP-78 の上に定義） | [03](JP-03.md) |
| `31892` | Drawing              | [01](JP-01.md), [02](JP-02.md), [03](JP-03.md) |
| `31893` | Drawing Collab Setting | [02](JP-02.md) |
| `31899` | Color Palette        | [04](JP-04.md) |

## Tags

| name      | value                       | other parameters        | JP-NIP |
| --------- | --------------------------- | ----------------------- | ------ |
| `size`    | 幅                          | 高さ                    | [01](JP-01.md) |
| `layers`  | レイヤーの数                 | --                      | [01](JP-01.md) |
| `collab`  | `follows` / `anyone` / `none` | --                    | [02](JP-02.md) |
| `history` | 設定                        | 時刻                    | [02](JP-02.md) |
| `mix`     | event id                    | アドレス                | [03](JP-03.md) |
| `scene`   | event id                    | アドレス, 小節          | [03](JP-03.md) |

## 今後

のすにゃ独自のもので、ほかのクライアントとの相互運用にかかわるもののうち、まだ文書にしていない候補です。

- **Yo**: NIP-25 の kind `7` のリアクション `:yo:`（NIP-30 のカスタム絵文字）を、相手の最新の kind `0` に送るもの。仕様は [kojira/nostr-yo](https://github.com/kojira/nostr-yo/blob/main/SPEC.md) にあります。
- **クラスターの発見**: NIP-66 の kind `30166`（リレーの報告）と kind `10166`（報告の間隔）を、`C` タグのクラスター名で問い合わせて、使うリレーを見つけるもの。投稿に付ける `["C", <クラスター名>]` タグもここに含まれます。

## License

All JP-NIPs are public domain（[CC0 1.0](LICENSE)）。
