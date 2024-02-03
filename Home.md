# Tubuyaki

「Tubuyaki」のwikiページです。

## What is Tubuyaki?

ツイッター風つぶやきアプリです。作者であるkita127のWeb力&ITエンジニア力を表現するために作っているポートフォリオアプリです。

## Implementation

- PHP
- Laravel
- Vue.js
- MySQL
- Apache
- Docker

## Design

- [[FrontEnd]]
- [[DataBase]]
- [[ディレクトリ構成|DirectoryStructure]]
- Test

### component

#### Service

- `Service`は各機能のビジネスロジック
- 入力がHTTPとかCLIとか関係なく使える
- データ領域もリポジトリで抽象化した層を経由してアクセスするため特定の実体に依存しない
- コントローラからの入り口としては`AnyFunctionService.php`を使う
- Laravel特有の機能も基本的には直接使用しない
  - サービスコンテナ
  - Eloquent
  - 使用する場合はこれらもInterfaceなどで抽象化してアクセスする
- `Illuminate\Support\Collection`は使用を許可する
  - `composer require illuminate/support`でLaravelなくても別途導入が可能
  - arrayだけでは流石に大変






