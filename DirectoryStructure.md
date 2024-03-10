# ディレクトリ構成

EntitiesやRepositoriesの詳細については[[DataBase]]を参照。

- app
    - Http
        - Request
            - バリデーションをするFormRequestを置く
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
- tests
    - lib
        - テストで使う共通ライブラリ
