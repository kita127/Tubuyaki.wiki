## ディレクトリ構成

EntitiesやRepositoriesの詳細については[[DataBase]]を参照。

- app
    - Services
        - AnyFunction
            - AnyFunctionService.php
                - コントローラからビジネスロジックへの入り口？
    - Repositories
        - User
            - UserRepository.php
            - ElqUserRepository.php
                - Eloquentが実態
            - MockUserRepository.php
                - ダミー
    - Entities
        - User.php
        - Article.php

### Services

- `Services`は各機能のビジネスロジックをまとめる
- 入力がHTTPとかCLIとか関係なく使える
- データ領域もリポジトリで抽象化した層を経由してアクセスするため特定の実体に依存しない
- コントローラからの入り口としては`XxxService.php`を使うa
- Laravel特有の機能も基本的には直接使用しない
    - サービスコンテナ
    - Eloquent
    - 使用する場合はこれもInterfaceなどで抽象化を経由してアクセスする

