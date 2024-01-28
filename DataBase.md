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

レイヤを以下の通り分けます。

- ビジネスロジック層
- リポジトリ層(インタフェース)
- インフラストラクチャ層
    - Eloquent
    - Mock

その他ポリシー

- ビジネスロジックとリポジトリ層はEntiryでやりとりする
- Entityはロジックを持たない
- ロジックを持つクラスはプロパティとしてEntityクラスを持つ

