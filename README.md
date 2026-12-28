# JP-NIPs

JP-NIPs は、日本の Nostr クライアントで使われている独自イベントの仕様をまとめたものです。どのクライアントでも実装できます。書き方は [nostr-protocol/nips](https://github.com/nostr-protocol/nips) に合わせています。本家の NIP ではありません。

> JP-NIPs documents custom Nostr event formats used by Japanese Nostr clients, written in the style of the official NIPs. They are not official NIPs.

- 番号は `JP-01` のように付けます。本家の NIP 番号とは関係ありません。
- 既存のイベントとの互換にかかわることは、各文書の末尾の「互換性の注意」に書いています。

## 一覧

- [JP-01: Drawings（お絵描き）](JP-01.md)
- [JP-02: Drawing Collaboration（コラボ・描き足し）](JP-02.md)
- [JP-03: Songs（曲）](JP-03.md)
- [JP-04: Song Forks（曲のフォーク）](JP-04.md)
- [JP-05: Song and Drawing Mix（曲と絵の組み合わせ）](JP-05.md)
- [JP-06: Color Palettes（パレット）](JP-06.md)
- [JP-07: Yo](JP-07.md)
- [JP-08: Song Lyrics（歌詞）](JP-08.md)
- [JP-09: Relay Clusters and Load-Aware Assignment（リレーのクラスターと負荷に応じた割り当て）](JP-09.md)

| 番号 | タイトル | kind | 状態 |
| ---- | -------- | ---- | ---- |
| [JP-01](JP-01.md) | Drawings | `31892` | draft |
| [JP-02](JP-02.md) | Drawing Collaboration | `31892`, `31893` | draft |
| [JP-03](JP-03.md) | Songs | `30078` | draft |
| [JP-04](JP-04.md) | Song Forks | `30078` | draft |
| [JP-05](JP-05.md) | Song and Drawing Mix | `30078`, `31892` | draft |
| [JP-06](JP-06.md) | Color Palettes | `31899` | draft |
| [JP-07](JP-07.md) | Yo | `7` | draft |
| [JP-08](JP-08.md) | Song Lyrics | `30078` | draft |
| [JP-09](JP-09.md) | Relay Clusters and Load-Aware Assignment | `30166`, `30167`, `30168`, `30169`, `31166`, `1068`, `1018` | draft |

## Event Kinds

| kind    | description          | JP-NIP |
| ------- | -------------------- | ------ |
| `7`     | Yo（NIP-25 のリアクション `:yo:` をプロフィールへ） | [07](JP-07.md) |
| `30078` | Song（`d` が `sfx-song/…`。NIP-78 の上に定義） | [03](JP-03.md), [04](JP-04.md), [05](JP-05.md), [08](JP-08.md) |
| `30166` | リレーの報告（NIP-66 の上に負荷と受けられる量を足す） | [09](JP-09.md) |
| `30167` | 外から測った稼働の記録 | [09](JP-09.md) |
| `30168` | 接続チケット | [09](JP-09.md) |
| `30169` | メンバーと重みのまとめ | [09](JP-09.md) |
| `31166` | クラスターのポリシー | [09](JP-09.md) |
| `31892` | Drawing              | [01](JP-01.md), [02](JP-02.md), [05](JP-05.md) |
| `31893` | Drawing Collab Setting | [02](JP-02.md) |
| `31899` | Color Palette        | [06](JP-06.md) |

## Tags

| name      | value                       | other parameters        | JP-NIP |
| --------- | --------------------------- | ----------------------- | ------ |
| `size`    | 幅                          | 高さ                    | [01](JP-01.md) |
| `layers`  | レイヤーの数                 | --                      | [01](JP-01.md) |
| `collab`  | `follows` / `anyone` / `none` | --                    | [02](JP-02.md) |
| `history` | 設定                        | 時刻                    | [02](JP-02.md) |
| `mix`     | event id                    | アドレス                | [05](JP-05.md) |
| `scene`   | event id                    | アドレス, 小節          | [05](JP-05.md) |
| `C`       | クラスター名                 | ポリシーのアドレス, バージョン | [09](JP-09.md) |
| `load`    | 0〜100                      | --                      | [09](JP-09.md) |
| `capacity` | 毎秒の書き込み件数          | 同時接続数              | [09](JP-09.md) |
| `U`       | 用途（`!` で断る）           | --                      | [09](JP-09.md) |
| `monitor` | 測った側のリレーの URL        | --                      | [09](JP-09.md) |
| `sync`    | 取り込み用の URL             | --                      | [09](JP-09.md) |
| `waiting` | 待たせている投稿の件数        | --                      | [09](JP-09.md) |
| `relay`   | メンバーの URL               | 重み, `load`            | [09](JP-09.md) |
| `busy`    | `1`                         | --                      | [09](JP-09.md) |

## License

All JP-NIPs are public domain（[CC0 1.0](LICENSE)）。
