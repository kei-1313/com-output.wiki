DB図
<img width="1235" alt="スクリーンショット 2024-04-07 14 23 33" src="https://github.com/kei-1313/com-output/assets/62284098/be205714-83d0-46b9-83d5-b2a460d84762">

Mermeid
```mermeid
erDiagram
  User {
    String id PK "ID"
    String name
    String email
    String profile "プロフィール"
    DateTime emailVerified
    String image
  }
  Account {
    String id PK "ID"
    String user_id FK "UserのID"
    String type "アカウントの種類"
    String provider "アカウントのプロバイダ"
    String providerAccountId "プロパイダが割り当てたID"
    String refresh_token "アクセストーク更新用のリフレッシュトークン @db.Text"
    String access_token "API用のアクセストークン @db.Text"
    Int expires_at "アクセストークンの有効期限"
    String token_type "アクセストークンのタイプ"
    String scope "アクセストークンの権限"
    String id_token "IDトークン @db.Text"
    String session_state "セッションの状態"
  }
  Session {
    String id PK "ID"
    String sessionToken UK
    String userId FK
    DataTime expires
  }
  VerificationToken {
    String identifier
    String token PK,UK
    DateTime expires
  }
  Post {
    String id PK "ID"
    String user_id FK "UserのID"
    String title "タイトル"
    String thumbnail "サムネのパス"
    DateTime created_at "作成日"
    DateTime updated_at "更新日"
  }
  PostFormatBase {
    String id PK "ID"
    String post_id FK "PostのID"
    String contents "独自のコンテンツ"
  }
  PostFormatChallenge {
	  String id PK "ID"
	  String post_id FK "PostのID"
	  String theme "テーマ"
	  String contents "独自コンテンツ"
  }
  Category {
    String id PK "ID"
    String label UK "カテゴリ名"
    String name UK "スラッグ"
    String icon "アイコン画像のパス？"
  }
  CategoryRelation {
    String post_id PK,FK "PostのID"
    String category_id PK,FK "CategoryのID"
  }
  Like {
    String id PK "ID"
    String post_id FK "PostのID"
    String user_id FK "UserのID"
  }
  User ||--o{ Post : "投稿"
  User ||--|{ Account : "アカウント"
  User ||--|{ Session : "セッション"
  User ||--o{ Like : "いいね"
  Post ||--|| PostFormatBase : "デフォルト"
  Post ||--|| PostFormatChallenge : "チャレンジ"
  Post ||--o{ CategoryRelation : "カテゴリー関係"
  Post ||--o{ Like : "いいね"
  Category ||--o{ CategoryRelation : "カテゴリー関係"
  
```