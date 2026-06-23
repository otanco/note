# Mermaidの表示テスト

GitHubでMermaidが正しく図解されるかテストします。

## 1. フローチャート（Flowchart）
四角やひし形、矢印を使って処理の流れを表現します。

```mermaid
graph TD
    A[VS Codeで編集] --> B(git commit & push)
    B --> C{リポジトリの種類は？}
    C -- Public --> D[PlantUMLもMermaidも動く]
    C -- Private --> E[Mermaidだけ動く]
```

## 2. シーケンス図

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant Client as ブラウザ (VS Code)
    participant Server as GitHubサーバー

    User->>Client: 編集してPushボタンを押す
    activate Client
    Client->>Server: 認証情報とデータを送信
    activate Server
    Server->>Server: データをリポジトリに保存
    Server-->>Client: 成功レスポンス
    deactivate Server
    Client-->>User: 画面に「同期完了」を表示
    deactivate Client
```