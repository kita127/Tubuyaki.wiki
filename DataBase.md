# DataBase

## ORM

使用するORマッパーはLaravelデフォルトのEloquentを使用します。

### 採用理由

候補としてはEloquentとDoctrineがありました。Eloquentを選択した主な理由は以下です。

- Laravelデフォルトであるため使用が容易
  - DoctrineはLaravelで使用するために一手間必要
- Laravel+Doctrineの情報が少なめ
  - DoctrineはSymfonyと使用するパターンが多いため
- Doctrineのテーブルの設定にアトリビュートを使用する書き方が好みではなかった

デザインパターンとしてリポジトリパターンを採用するため、DataMapper系のDoctrineは魅力的でしたが、その他の部分でEloquentにメリットがあると感じたためEloquentを採用しました。

## デザインパターン

デザインパターンはリポジトリパターンを採用しています。

### レイヤ

レイヤを以下の通り分けています。

- ビジネスロジック層
- リポジトリ層(インタフェース)
- リポジトリ層(実体)
  - Eloquent
  - Mock

```mermaid
graph TD;
    A(アプリケーション)<-->|Entity| B(インタフェース);
    subgraph リポジトリ;
    B---C(Eloquent);
    B---D(Mock)
    end;
    C---E[(データベース)]
```

### ポリシー

- ビジネスロジックとリポジトリ層はEntiryでやりとりする
- Entityはロジックを持たない
- ロジックを持つクラスはプロパティとしてEntityクラスを持つ
- RDBにおいてリレーションの関係にあるテーブル同士も原則同じリポジトリ、エンティティで管理する
  - `article`と`article_detail`のようなテーブルがあった場合、ひとつの`article`エンティティとして扱う

## 命名規則

`user`というエンティティを扱う場合を例とします。

- エンティティ
  - User
- リポジトリ(インタフェース)
  - UserRepository
- リポジトリ(実体)
  - Eloquent
    - ElqUserRepository
  - Mock
    - MockUserRepository