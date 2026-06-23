# PlantUMLの表示テスト

GitHubでPlantUMLが正しくレンダリングされるかテストします。

```plantuml
@startuml
skinparam handwritten true
actor ユーザー as User
participant "GitHubリポジトリ (note)" as Repo

User -> Repo: plantuml.md を閲覧
activate Repo
Repo -> Repo: PlantUMLコードを解析・SVGに変換
User <-- Repo: きれいな図を表示
deactivate Repo
@enduml
```