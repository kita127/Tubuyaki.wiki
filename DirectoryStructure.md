# ディレクトリ構成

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
