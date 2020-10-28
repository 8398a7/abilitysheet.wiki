# VersionUpで対応すること一覧

## 作業履歴

- [キャノンボール対応 #1045](https://github.com/8398a7/abilitysheet/issues/1045)
- [HeroicVerse対応 #1340](https://github.com/8398a7/abilitysheet/issues/1340)
- [BISTROVER対応 IIDX-135](https://839.atlassian.net/browse/IIDX-135)

## やること

- 段位関係
  - バージョンアップ直後は八段までしか解禁されていないので、絞る必要がある
    - 基本的には環境変数を絞るだけ
  - 八段にしたいのであれば、2016/11/20時点では `IIDX_GRADE=4`
    - 特に段位周りでコメントアウトは不要
- スコア関係
  - scoresモデルに保存される情報を次のバージョンにする必要がある
    - `IIDX_VERSION` の環境変数を1個上げる
  - 既存のscoresのランプ情報だけ新しいバージョンのスコアとしてレコードを作る必要がある
    - `User.version_up!` を叩くと指定された `IIDX_VERSION` で全ユーザ分作り直す
- バージョン名登録
  - models/concerns/static.rbあたりに新しいバージョン名を数字と名前を登録する
- iidx.me関係
  - 大体バージョンアップ直後は対応されていないのでオフにする必要がある
    - 環境変数 `iidxme` がfalseになっていれば全部オフになるはず
  - spec
    - real通信系は一旦全部xitにする必要がある
