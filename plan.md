# 開発計画 / Development Plan
# kids_english_rpg_pronunciation MVP

## 1. プロジェクト概要

3〜6歳の幼児向けWeb英語発音ゲームアプリ「ことば魔法使いRPG（仮）」のMVP開発計画。

### 1.1 主要機能
- 音声認識による英語発音ゲーム
- 6カテゴリ × 複数語彙の学習コンテンツ
- ステージベースのバトルシステム
- 保護者向けダッシュボード

### 1.2 ターゲットデバイス
- スマートフォン／タブレット（Web）
- タッチ操作 + マイク入力

---

## 2. 技術スタック（推奨案）

### 2.1 フロントエンド
- **フレームワーク**: React + TypeScript
- **状態管理**: React Context API または Zustand
- **スタイリング**: Tailwind CSS + CSS-in-JS（emotion）
  - **レスポンシブ対応**: モバイルファースト、縦向き（ポートレート）優先
- **アニメーション**: Framer Motion
- **音声認識**: Web Speech API（Speech Recognition API）
  - **音量取得**: Web Audio API（AudioContext）
- **ビルドツール**: Vite

### 2.2 バックエンド（軽量構成）
- **言語**: TypeScript
- **ランタイム**: Node.js
- **フレームワーク**: Express.js または Hono
- **データベース**: SQLite（開発初期）→ PostgreSQL（本番）
- **ORM**: Prisma

### 2.3 インフラ
- **ホスティング**: Vercel または Netlify（フロント）
- **バックエンド**: Railway または Render（API）
- **ストレージ**: ローカルストレージ（v1）→ S3（音声ファイル等、将来）

### 2.4 開発ツール
- **バージョン管理**: Git + GitHub
- **パッケージマネージャー**: pnpm
- **リンター**: ESLint + Prettier
- **テスト**: Vitest（ユニット）+ Playwright（E2E）
- **パフォーマンス監視**: Lighthouse、Web Vitals
- **デバイステスト**: Chrome DevTools（モバイルエミュレーション）、実機テスト

---

## 3. 開発フェーズ

### Phase 0: 環境構築・基礎設計（1週間）
- [ ] リポジトリ初期化
- [ ] フロントエンド・バックエンドプロジェクト構築
- [ ] データベーススキーマ設計
- [ ] 語彙データの JSON/DB 化
- [ ] デザインシステム基礎（色、タイポグラフィ、コンポーネント）
  - [ ] 縦向き（ポートレート）レイアウト設計
  - [ ] タッチ操作に最適化したコンポーネント設計
- [ ] コンテンツ設計
  - [ ] ランク別フィードバックフレーズ集の作成
    - [ ] GREAT: "Perfect!" "Amazing!" "Excellent!" など
    - [ ] GOOD: "Great!" "Good job!" "Well done!" など
    - [ ] NICE TRY: "Nice try!" "Almost!" "Keep going!" など
  - [ ] ステージ別テーマ・アイコンデザイン仕様
    - [ ] 6カテゴリのビジュアルテーマ定義
- [ ] 報酬システム設計（報酬タイプ定義、アセット仕様）
- [ ] パフォーマンス目標設定
  - [ ] 音声認識レスポンス目標: 1-2秒以内
  - [ ] 画面遷移目標: 0.5秒以内

### Phase 1: コアゲームロジック実装（2〜3週間）
- [ ] 音声認識エンジン統合（Web Speech API）
  - [ ] レスポンスタイム計測（マイク押下→判定完了）
  - [ ] 1-2秒以内の目標達成を確認
- [ ] 発音評価ロジック実装（GREAT/GOOD/NICE TRY 判定）
  - [ ] 認識テキスト・信頼度による判定
  - [ ] 音量レベルチェック（しきい値設定）
  - [ ] 発話時間チェック（極端に短い発話を除外）
  - [ ] 無音・ノイズのみの検出と再チャレンジUI
- [ ] バトルシステム実装
  - [ ] ダメージ計算ロジック
  - [ ] ターン進行管理
  - [ ] HP管理
  - [ ] バトル種別（通常 / ボス）の判定
- [ ] ステージ進行ロジック実装（StageRun コントローラー）
  - [ ] ステージ内バトル管理（通常3バトル + ボス1バトル）
  - [ ] バトル間の進行制御
  - [ ] ステージクリア条件の判定
- [ ] 語彙データ管理
  - [ ] VocabularyItem モデル実装
  - [ ] カテゴリ別語彙取得API

### Phase 2: UI実装 - 基本画面（2〜3週間）
- [ ] デバイス対応・レイアウト設計
  - [ ] 縦向き（ポートレート）レイアウトの実装と検証
  - [ ] タッチ操作のみで全機能が利用可能であることを確認
  - [ ] マイク入力のみで音声機能が完結することを確認
  - [ ] マウス・キーボード操作パスの排除または最小化
- [ ] タイトル画面
  - [ ] 縦向きレイアウト対応
  - [ ] 大きなタップターゲット（幼児向け）
  - [ ] メインボタン実装
    - [ ] 「あそぶ」ボタン（子ども用）→ ステージ選択画面へ
  - [ ] サブボタン実装
    - [ ] 「おうちのかたへ」ボタン（保護者用）
    - [ ] PIN認証フロー実装
    - [ ] 保護者ダッシュボードへの導線
- [ ] ステージ選択画面
  - [ ] 縦向きレイアウト対応
  - [ ] タッチ操作のみでステージ選択可能
  - [ ] 6つのカテゴリ別ステージアイコン実装
    - [ ] 挨拶・マナー（街の入口など）
    - [ ] 家族・自己紹介（家・村）
    - [ ] 色・数（カラフルな広場）
    - [ ] 食べ物・飲み物（キッチン・レストラン）
    - [ ] 動物（森・牧場）
    - [ ] からだ・行動（運動場など）
  - [ ] 各ステージアイコンの情報表示
    - [ ] ステージ名
    - [ ] テーマ別イラスト・アイコン
    - [ ] クリア状況バッジ（星マーク等）
- [ ] バトル画面
  - [ ] 縦向きレイアウト対応
  - [ ] 敵キャラクター表示
  - [ ] プレイヤーキャラクター
  - [ ] 英語表現表示領域
  - [ ] マイクボタン（大きく、タッチしやすい）
  - [ ] ランク表示（GREAT/GOOD/NICE TRY）
  - [ ] ランク別フィードバックコピー実装
    - [ ] GREAT: "Perfect!" "Amazing!" など祝福的なフレーズ
    - [ ] GOOD: "Great!" "Good job!" など成功を強化するフレーズ
    - [ ] NICE TRY: "Nice try!" "Almost!" など再チャレンジを促すフレーズ
  - [ ] HPバー
  - [ ] 再チャレンジUI（無音・ノイズ検出時）
  - [ ] 画面遷移パフォーマンス検証（0.5秒以内）
- [ ] ステージクリア画面
  - [ ] 縦向きレイアウト対応
  - [ ] クリア祝福演出
  - [ ] 報酬表示（経験値・アイテム・バッジ等）
  - [ ] よく発音した単語表示（任意）
  - [ ] CTAボタン実装（3つの選択肢）
    - [ ] 「もういちど」ボタン → 同じステージを最初から再プレイ
    - [ ] 「つぎのステージへ」ボタン → ステージ選択画面に遷移
    - [ ] 「おしまい／タイトルへ戻る」ボタン → タイトル画面に遷移
  - [ ] CTA遷移ロジックの実装
- [ ] 安全要件の実装・検証（受入基準として明記）
  - [ ] タイトル・ステージ選択・バトル画面に外部リンクが一切存在しないことを確認
  - [ ] タイトル・ステージ選択・バトル画面に広告が一切表示されないことを確認
  - [ ] 子ども操作フローに個人情報入力フォーム（氏名・生年月日等）が存在しないことを確認
  - [ ] 全画面でこれらの要件をチェックリストで検証

### Phase 3: データ永続化・ログ機能（1〜2週間）
- [ ] PlaySession 記録
- [ ] Battle ログ保存
- [ ] Utterance（発話）ログ保存
- [ ] 報酬システムデータ保存（獲得報酬ログ）
- [ ] 保護者向けダッシュボードAPI
  - [ ] プレイ時間集計
  - [ ] バトル数・ステージクリア数集計
  - [ ] 発話履歴取得（カテゴリ情報含む）
  - [ ] 単語別発話回数集計（カテゴリ別）
  - [ ] カテゴリ別取り組み傾向集計

### Phase 4: 保護者向けダッシュボード実装（1週間）
- [ ] ダッシュボード画面UI
- [ ] プレイサマリー表示（期間別）
  - [ ] 今日のプレイ時間・バトル数・ステージクリア数
  - [ ] 直近7日間のプレイ時間・バトル数・ステージクリア数
  - [ ] 期間フィルター機能（今日/1週間/1ヶ月）
- [ ] 発話した単語・フレーズ一覧（カテゴリ表示付き、期間フィルター対応）
- [ ] TOP3表示（よく使った単語、期間別）
- [ ] カテゴリ別取り組みハイライト（「よく遊んだカテゴリ」、期間別）
- [ ] ダッシュボードのコピー・トーン設計
  - [ ] ポジティブトーン指針の定義（「がんばりの可視化」にフォーカス）
  - [ ] 「不足」や「課題」を強調する表現の排除
  - [ ] 受入可能なフレーズ集の作成
    - 例: 「今週は3日遊びました」「apple を10回発音しました」
    - NG例: 「まだ◯◯ができていません」「◯◯が不足しています」
  - [ ] 全ダッシュボード文言のレビューとトーン検証
- [ ] 簡易認証（PIN等）

### Phase 5: ビジュアル・演出強化（1〜2週間）
- [ ] キャラクターイラスト・アニメーション
- [ ] ステージ別アイコン・背景イラスト
  - [ ] 6つのカテゴリ別テーマイラスト
- [ ] 攻撃魔法エフェクト（ランク別）
  - [ ] GREAT: 最も派手で気持ちよいエフェクト
  - [ ] GOOD: 中程度のエフェクト
  - [ ] NICE TRY: かわいらしい小さな攻撃エフェクト
- [ ] 敵の反応アニメーション
- [ ] 報酬演出（ステージクリア時のアニメーション・アイコン）
- [ ] サウンドエフェクト
- [ ] ランク別音声フィードバック（任意）
  - [ ] GREAT: 祝福的な音声（"Perfect!" "Amazing!"）
  - [ ] GOOD: 成功を強化する音声（"Great!" "Good job!"）
  - [ ] NICE TRY: 再チャレンジを促す音声（"Nice try!" "Almost!"）
- [ ] BGM（任意）

### Phase 6: テスト・調整（1〜2週間）
- [ ] ユニットテスト（コアロジック）
  - [ ] ステージ進行ロジック（通常3バトル + ボス1バトル）のテスト
  - [ ] バトル種別判定のテスト
- [ ] E2Eテスト（主要フロー）
  - [ ] ステージフルプレイ（通常3バトル + ボス1バトル → ステージクリア）
  - [ ] ステージクリア後のCTA分岐（もういちど/次へ/終わり）
- [ ] パフォーマンステスト（NFR達成確認）
  - [ ] 音声認識レスポンスタイムの計測と検証
    - [ ] マイクボタン押下→判定完了→攻撃演出開始: 1-2秒以内
    - [ ] 目標未達の場合は最適化を実施
  - [ ] 画面遷移時間の計測と検証
    - [ ] 全画面遷移が 0.5秒以内に完了することを確認
    - [ ] 目標未達の場合は最適化を実施
  - [ ] パフォーマンス計測ツールの導入（Lighthouse、Web Vitals等）
- [ ] 音声認識精度調整
  - [ ] 音量・発話時間のしきい値調整
  - [ ] ランク出現率の検証（GREAT 10-15%, GOOD 60-70%, NICE TRY 15-25%）
- [ ] ダメージバランス調整
- [ ] デバイス対応検証
  - [ ] 縦向き（ポートレート）レイアウトの動作確認（複数デバイス）
  - [ ] タッチ操作のみで全機能が利用可能であることを実機で確認
  - [ ] マイク入力の動作確認（複数デバイス）
- [ ] 子ども向けUXテスト（実機）
  - [ ] 実際の幼児によるプレイテスト
  - [ ] タッチ操作の使いやすさ検証
  - [ ] ランク別フィードバックの検証
    - [ ] GREAT/GOOD/NICE TRY それぞれのフレーズが表示されることを確認
    - [ ] 子どもがポジティブに受け取れるかを検証
- [ ] 安全要件の最終検証（QA チェックリスト）
  - [ ] 全子ども操作画面（タイトル・ステージ選択・バトル・ステージクリア）の監査
  - [ ] 外部リンクが一切存在しないことを確認（<a href>タグの検索等）
  - [ ] 広告コードが一切含まれていないことを確認
  - [ ] 個人情報入力フォーム（氏名・メールアドレス・生年月日等）が存在しないことを確認
  - [ ] コンテンツレビュー（不適切な表現・画像がないこと）
  - [ ] 安全要件チェックリスト文書の作成と全項目クリア
- [ ] 保護者ダッシュボードのトーン検証
  - [ ] 全文言がポジティブトーン指針に準拠していることを確認
  - [ ] 「不足」「課題」を強調する表現が含まれていないことを確認
  - [ ] 受入可能なフレーズ集との照合

### Phase 7: デプロイ・リリース準備（1週間）
- [ ] 本番環境セットアップ
- [ ] CI/CD構築
- [ ] ドキュメント整備
- [ ] リリースノート作成

---

## 4. データベース設計

### 4.1 スキーマ設計（Prisma）

```prisma
// ChildUser
model ChildUser {
  id          String        @id @default(cuid())
  displayName String
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt
  sessions    PlaySession[]
  battles     Battle[]
  utterances  Utterance[]
}

// PlaySession
model PlaySession {
  id               String    @id @default(cuid())
  childUserId      String
  childUser        ChildUser @relation(fields: [childUserId], references: [id])
  startedAt        DateTime  @default(now())
  endedAt          DateTime?
  totalPlaySeconds Int       @default(0)
  battleCount      Int       @default(0)
  stageClearCount  Int       @default(0)
  battles          Battle[]
  utterances       Utterance[]
}

// Stage
model Stage {
  id                   String   @id
  name                 String
  category             String
  description          String?
  order                Int
  isUnlockedByDefault  Boolean  @default(true)
  normalBattleCount    Int      @default(3)
  hasBoss              Boolean  @default(true)
  battles              Battle[]
  vocabularyItems      VocabularyItem[]
}

// EnemyTemplate
model EnemyTemplate {
  id          String   @id
  name        String
  stageId     String
  type        String   // "normal" or "boss"
  baseHp      Int
  spriteKey   String?
  description String?
  battles     Battle[]
}

// VocabularyItem
model VocabularyItem {
  id         String      @id
  english    String
  japanese   String
  type       String      // "word" or "phrase"
  category   String
  stageId    String?
  stage      Stage?      @relation(fields: [stageId], references: [id])
  note       String?
  utterances Utterance[]
}

// Battle
model Battle {
  id              String         @id @default(cuid())
  sessionId       String
  session         PlaySession    @relation(fields: [sessionId], references: [id])
  childUserId     String
  childUser       ChildUser      @relation(fields: [childUserId], references: [id])
  stageId         String
  stage           Stage          @relation(fields: [stageId], references: [id])
  enemyTemplateId String
  enemyTemplate   EnemyTemplate  @relation(fields: [enemyTemplateId], references: [id])
  type            String         // "normal" or "boss"
  startedAt       DateTime       @default(now())
  endedAt         DateTime?
  greatCount      Int            @default(0)
  goodCount       Int            @default(0)
  niceTryCount    Int            @default(0)
  isVictory       Boolean        @default(false)
  totalTurns      Int            @default(0)
  utterances      Utterance[]
}

// Utterance
model Utterance {
  id               String         @id @default(cuid())
  battleId         String
  battle           Battle         @relation(fields: [battleId], references: [id])
  sessionId        String
  session          PlaySession    @relation(fields: [sessionId], references: [id])
  childUserId      String
  childUser        ChildUser      @relation(fields: [childUserId], references: [id])
  stageId          String
  vocabularyItemId String
  vocabularyItem   VocabularyItem @relation(fields: [vocabularyItemId], references: [id])
  turnIndex        Int
  rank             String         // "GREAT", "GOOD", "NICE_TRY"
  rawRecognizedText String?
  confidenceScore  Float?
  durationMillis   Int?
  volumeLevel      Float?
  createdAt        DateTime       @default(now())
}

// Reward（報酬テンプレート定義）
model Reward {
  id          String        @id
  name        String
  type        String        // "experience" | "item" | "badge"
  description String?
  iconKey     String?
  value       Int?          // 経験値の場合の値
  stageRewards StageReward[]
}

// StageReward（ステージクリア時の報酬ログ）
model StageReward {
  id          String    @id @default(cuid())
  childUserId String
  stageId     String
  rewardId    String
  reward      Reward    @relation(fields: [rewardId], references: [id])
  earnedAt    DateTime  @default(now())
}
```

---

## 5. API設計（REST）

### 5.1 語彙API
- `GET /api/vocabulary` - 全語彙取得
- `GET /api/vocabulary/:id` - 語彙詳細
- `GET /api/vocabulary?category=greetings` - カテゴリ別語彙

### 5.2 ステージAPI
- `GET /api/stages` - ステージ一覧
- `GET /api/stages/:id` - ステージ詳細

### 5.3 バトルAPI
- `POST /api/battles` - バトル開始
- `POST /api/battles/:id/utterances` - 発話記録
- `PUT /api/battles/:id/complete` - バトル完了
- `POST /api/stages/:id/complete` - ステージクリア（報酬発行）

### 5.4 報酬API
- `GET /api/rewards` - 報酬一覧
- `GET /api/rewards/:childUserId/history` - 獲得報酬履歴

### 5.5 保護者ダッシュボードAPI
- `GET /api/dashboard/summary?childUserId=xxx&period=today|week|month` - プレイサマリー（プレイ時間・バトル数・ステージクリア数、期間別）
- `GET /api/dashboard/utterances?childUserId=xxx&days=7` - 発話履歴（カテゴリ情報含む、期間指定可能）
- `GET /api/dashboard/top-words?childUserId=xxx&limit=3&days=7` - よく使った単語TOP3（期間指定可能）
- `GET /api/dashboard/category-stats?childUserId=xxx&days=7` - カテゴリ別取り組み統計（期間指定可能）

---

## 6. UI/UX設計ポイント

### 6.1 デザイン原則
- **大きなタップターゲット**（幼児でも押しやすい、最低 44x44px 推奨）
- **明るく楽しい色使い**（原色中心）
- **シンプルなナビゲーション**（戻るボタンは常に表示）
- **即座のフィードバック**（タップ→即反応）

### 6.2 デバイス対応（NFR）
- **縦向き（ポートレート）レイアウト必須**
  - 全画面が縦向きで快適に利用できること
  - 横向き対応は v1 では任意（将来拡張）
- **タッチ操作のみで完結**
  - マウス・キーボードに依存しない設計
  - ホバー効果は使用しない（タッチデバイスで動作しないため）
- **マイク入力のみで音声機能が完結**
  - 外部マイクや特別なハードウェア不要

### 6.3 パフォーマンス要件（NFR）
- **音声認識レスポンス**: マイクボタン押下 → 判定完了 → 攻撃演出開始まで **1-2秒以内**
- **画面遷移**: 全画面遷移が **0.5秒以内** に完了すること
- **子どもがストレスを感じない速度**を最優先

### 6.4 安全要件（NFR）
- **広告表示**: v1 では外部広告を表示しない
- **外部リンク**: 子どもの操作経路から任意の外部Webページに遷移できるリンクは設置しない
- **個人情報入力**: 子どもの本名など不要な個人情報を入力させない
- **コミュニケーション**: チャット機能や他ユーザーとの直接的なやりとりは実装しない

### 6.5 画面遷移フロー
```
タイトル画面
  ├─ あそぶ → ステージ選択
  │              └─ ステージ選択 → ステージ開始（StageRun）
  │                                  ├─ 通常バトル1 → バトル終了
  │                                  ├─ 通常バトル2 → バトル終了
  │                                  ├─ 通常バトル3 → バトル終了
  │                                  └─ ボスバトル → バトル終了
  │                                       └─ ステージクリア画面
  │                                            ├─ もういちど → 同じステージを最初から
  │                                            ├─ つぎのステージへ → ステージ選択画面
  │                                            └─ おしまい → タイトル画面
  └─ おうちのかたへ → 保護者ダッシュボード
```

### 6.6 音声認識UX
1. マイクボタンを大きく表示（タッチしやすいサイズ）
2. タップ時に視覚的フィードバック（ボタンが光る等）
3. 録音中は波形アニメーション表示
4. 判定中はローディングアニメーション（短時間、1-2秒以内に完了）
5. **結果表示（ランク別フィードバック）**
   - **GREAT**: 最も派手で気持ちよい魔法演出 + 大ダメージ
     - フレーズ例: "Perfect!" "Amazing!" "Excellent!"
     - 子どもが誇らしく感じる文言
   - **GOOD**: 中程度の演出 + 中ダメージ
     - フレーズ例: "Great!" "Good job!" "Well done!"
     - 十分に気持ちよいポジティブな文言
   - **NICE TRY**: かわいらしい小さな攻撃演出 + 小ダメージ
     - フレーズ例: "Nice try!" "Almost!" "Keep going!"
     - 再チャレンジを促す前向きな文言
     - 失敗ではなく「小さい成功」として扱う
6. **再チャレンジUI**（無音・ノイズ検出時）
   - 「もういちど言ってみよう！」などの優しいメッセージ
   - マイクボタンを再度タップできる状態に戻す
   - ターンは消費しない（発話ログに記録しない）

### 6.7 保護者ダッシュボードのトーン指針
- **目的**: 子どものがんばりを可視化し、保護者が成長を前向きに確認できるようにする
- **トーンの原則**:
  - 「がんばりの可視化」にフォーカスする
  - 「不足」「課題」「できていない部分」を強調しない
  - ポジティブな表現を使用する
- **受入可能なフレーズ例**:
  - 「今週は3日遊びました」
  - 「apple を10回発音しました」
  - 「Thank you をたくさん使っています」
  - 「今日は動物ステージをよく遊びました」
- **避けるべきフレーズ例**:
  - 「まだ◯◯ができていません」
  - 「◯◯が不足しています」
  - 「◯◯を改善する必要があります」
  - 「◯◯の発音が悪いです」

---

## 7. 音声認識・評価ロジック設計

### 7.1 Web Speech API 利用
```typescript
// 疑似コード
const recognition = new webkitSpeechRecognition();
recognition.lang = 'en-US';
recognition.continuous = false;
recognition.interimResults = false;

let audioContext: AudioContext;
let volumeLevel: number = 0;
let recordingStartTime: number;
let recordingDuration: number = 0;

// 音量取得（Web Audio API使用）
function captureVolumeLevel() {
  // マイク入力からリアルタイムに音量を測定
  // volumeLevel に 0〜1 の値を設定
}

recognition.onstart = () => {
  recordingStartTime = Date.now();
  captureVolumeLevel();
};

recognition.onresult = (event) => {
  recordingDuration = Date.now() - recordingStartTime;
  const transcript = event.results[0][0].transcript;
  const confidence = event.results[0][0].confidence;

  const result = evaluatePronunciation(
    targetWord,
    transcript,
    confidence,
    volumeLevel,
    recordingDuration
  );

  if (result.shouldRetry) {
    // 無音・ノイズのみの場合：再チャレンジUIを表示
    showRetryPrompt();
  } else {
    // ランクを表示してゲーム続行
    showRank(result.rank); // "GREAT" | "GOOD" | "NICE_TRY"
  }
};
```

### 7.2 ランク判定ロジック（改訂版）
```typescript
interface EvaluationResult {
  rank?: "GREAT" | "GOOD" | "NICE_TRY";
  shouldRetry: boolean;
}

function evaluatePronunciation(
  targetWord: string,
  recognizedText: string,
  confidence: number,
  volumeLevel: number,
  durationMs: number
): EvaluationResult {
  // 1. 無音・ノイズチェック（最優先）
  const MIN_VOLUME = 0.1;  // 最小音量しきい値
  const MIN_DURATION = 300; // 最小発話時間（ms）

  if (volumeLevel < MIN_VOLUME || durationMs < MIN_DURATION || !recognizedText) {
    return { shouldRetry: true }; // 再チャレンジを促す
  }

  // 2. テキスト類似度計算
  const normalized = normalizeText(recognizedText);
  const similarity = calculateSimilarity(targetWord, normalized);

  // 3. ランク判定（音量・時間の条件も含む）
  if (similarity > 0.9 && confidence > 0.85 && volumeLevel > 0.5) {
    return { rank: "GREAT", shouldRetry: false };
  }

  if (similarity > 0.7 && confidence > 0.6 && volumeLevel > 0.3) {
    return { rank: "GOOD", shouldRetry: false };
  }

  // それ以外はNICE TRY（ささやき声でも最低限の音があればOK）
  return { rank: "NICE_TRY", shouldRetry: false };
}
```

### 7.3 調整方針
- 初期実装後、実際の幼児の発話データで閾値を調整
- **ランク出現率の目標**:
  - GREAT: 出現率 10-15% を目安
  - GOOD: 出現率 60-70% を目安
  - NICE_TRY: 出現率 15-25% を目安
- **音量・発話時間のしきい値調整**:
  - MIN_VOLUME: 実機テストで幼児の通常発話レベルを測定し調整
  - MIN_DURATION: 単語の長さに応じて調整（短い単語は200ms、長いフレーズは500ms等）
- **再チャレンジ率の監視**:
  - 再チャレンジ発生率が20%を超える場合、しきい値が厳しすぎる可能性
  - 5%未満の場合、無音検出が甘すぎる可能性

---

## 8. ステージ進行ロジック設計

### 8.1 ステージ構成

各ステージは以下の構成で進行する：
- **通常バトル × 3**
- **ボスバトル × 1**
- 合計 4 バトルを完了すると、ステージクリアとなる

### 8.2 StageRun コントローラー

ステージ内のバトル進行を管理する責務：
1. **バトルシーケンス管理**
   - 現在のバトル番号（1〜4）を保持
   - 次のバトルが「通常」か「ボス」かを判定
2. **敵の選択**
   - バトル番号 1〜3: 通常敵をランダムまたは順番に選択
   - バトル番号 4: ボス敵を選択
3. **進行状態の管理**
   - 各バトル終了後、次のバトルへ遷移
   - 4バトル目（ボス）終了後、ステージクリア画面へ遷移
4. **クリア条件の判定**
   - 全4バトル勝利でステージクリア
   - ステージクリア時に報酬を発行

### 8.3 実装方針

```typescript
class StageRunController {
  stageId: string;
  currentBattleIndex: number = 0; // 0〜3
  totalBattles: number = 4;

  getNextBattle() {
    const battleType = this.currentBattleIndex < 3 ? "normal" : "boss";
    const enemy = this.selectEnemy(battleType);
    return { enemy, battleType };
  }

  onBattleComplete() {
    this.currentBattleIndex++;

    if (this.currentBattleIndex >= this.totalBattles) {
      // ステージクリア
      this.transitionToStageClear();
    } else {
      // 次のバトルへ
      this.startNextBattle();
    }
  }
}
```

---

## 9. ダメージバランス実装

### 9.1 通常バトル（N=3）
```typescript
// 通常敵HP: 300
const NORMAL_ENEMY_HP = 300;

// ダメージ設定
const DAMAGE = {
  GREAT: 150,  // 2回で倒せる (300 / 2 = 150)
  GOOD: 100,   // 3回で倒せる (300 / 3 = 100)
  NICE_TRY: 60 // 5回で倒せる (300 / 5 = 60)
};
```

### 9.2 ボスバトル（N=6）
```typescript
// ボスHP: 600
const BOSS_HP = 600;

const BOSS_DAMAGE = {
  GREAT: 120,   // 5回で倒せる (600 / 5 = 120)
  GOOD: 100,    // 6回で倒せる (600 / 6 = 100)
  NICE_TRY: 75  // 8回で倒せる (600 / 8 = 75)
};
```

---

## 10. テスト戦略

### 10.1 ユニットテスト
- 発音評価ロジック
- ダメージ計算ロジック
- ランク判定
- 語彙データ操作
- ステージ進行ロジック（StageRun コントローラー）

### 10.2 統合テスト
- API エンドポイント
- データベース操作
- セッション管理

### 10.3 E2Eテスト
- タイトル → ステージ選択 → ステージフルプレイ（通常3 + ボス1） → クリア（フルフロー）
- ステージクリア後のCTA分岐（もういちど/次へ/終わり）
- 保護者ダッシュボードアクセス
- 発話ログの記録・表示

### 10.4 UXテスト（実機）
- 幼児による実機テスト
- 音声認識精度検証
- UI操作性確認

---

## 11. デプロイ・運用

### 11.1 環境
- **開発**: localhost
- **ステージング**: Vercel Preview
- **本番**: Vercel Production + Railway（API）

### 11.2 CI/CD
- GitHub Actions
- Push to main → 自動デプロイ（ステージング）
- Release tag → 本番デプロイ

### 11.3 モニタリング
- エラー監視: Sentry
- アクセス解析: Vercel Analytics
- 音声認識ログ収集（内部DB）

---

## 12. リスク・課題

### 12.1 音声認識精度
- **リスク**: 幼児の発音は不明瞭な場合が多く、認識率が低い可能性
- **対策**: NICE_TRY 判定を寛容に設定、フォールバック機能

### 12.2 ブラウザ対応
- **リスク**: Web Speech API は Safari で制限あり
- **対策**: 代替API検討（Azure Speech、Google Cloud Speech-to-Text）

### 12.3 ネットワーク遅延・パフォーマンス
- **リスク**: 音声認識APIの応答遅延により、1-2秒の目標を達成できない可能性
- **対策**:
  - Phase 1 から継続的にレスポンスタイムを計測
  - ローディング演出の最適化
  - 必要に応じてクライアント側の処理を最適化
  - オフライン対応（将来）

### 12.4 デバイス互換性
- **リスク**:
  - 一部のモバイルブラウザで Web Speech API が動作しない
  - デバイスによってマイク権限の取得方法が異なる
  - 縦向きレイアウトが一部デバイスで崩れる可能性
- **対策**:
  - Phase 6 で複数デバイス・ブラウザでの動作確認を徹底
  - 必要に応じて代替API検討（Azure Speech、Google Cloud Speech-to-Text）
  - レスポンシブデザインのテスト自動化

### 12.5 コンテンツ量
- **リスク**: MVP では語彙数が限定的
- **対策**: データ駆動設計で拡張しやすい構造を維持

### 12.6 安全要件の遵守
- **要件**:
  - 子ども操作フローに外部リンク・広告を含めない
  - 不要な個人情報入力を避ける
  - 不適切なコンテンツを排除
- **対策**:
  - Phase 2 で実装時に安全基準を明示
  - Phase 6 で専用の安全要件検証チェックリストを実施
  - コードレビュー時に外部リンク・広告・個人情報フォームがないことを確認

---

## 13. 開発スケジュール（目安）

| フェーズ | 期間 | 完了予定 |
|---------|------|---------|
| Phase 0: 環境構築 | 1週間 | Week 1 |
| Phase 1: コアロジック | 2-3週間 | Week 4 |
| Phase 2: UI実装 | 2-3週間 | Week 7 |
| Phase 3: ログ機能 | 1-2週間 | Week 9 |
| Phase 4: ダッシュボード | 1週間 | Week 10 |
| Phase 5: 演出強化 | 1-2週間 | Week 12 |
| Phase 6: テスト | 1-2週間 | Week 14 |
| Phase 7: デプロイ | 1週間 | Week 15 |

**総開発期間**: 約 3〜4ヶ月

---

## 14. Next Steps（直近のアクション）

1. **技術スタック確定**
   - React + TypeScript + Vite
   - Prisma + SQLite
   - Web Speech API

2. **リポジトリ初期化**
   ```bash
   pnpm create vite kids-english-rpg --template react-ts
   cd kids-english-rpg
   pnpm install
   ```

3. **Prisma セットアップ**
   ```bash
   pnpm add -D prisma
   pnpm add @prisma/client
   pnpm prisma init --datasource-provider sqlite
   ```

4. **語彙データJSON作成**
   - 10章の語彙リストを `data/vocabulary.json` として保存

5. **コンテンツ設計**
   - ランク別フィードバックフレーズ集の作成（`data/feedback-phrases.json`）
     - GREAT: "Perfect!", "Amazing!", "Excellent!" など複数パターン
     - GOOD: "Great!", "Good job!", "Well done!" など
     - NICE TRY: "Nice try!", "Almost!", "Keep going!" など
   - ステージ別テーマ・アイコンデザイン仕様書の作成
     - 6カテゴリ（挨拶・家族・色数・食べ物・動物・からだ）のビジュアルテーマ定義

6. **報酬データ定義**
   - 報酬タイプ（経験値、アイテム、バッジ）を `data/rewards.json` として保存
   - ステージごとの報酬マッピング定義

7. **デザインシステム基礎構築**
   - Tailwind CSS設定
   - カラーパレット定義
   - 基本コンポーネント（Button, Card等）

---

## 15. 参考資料

- **仕様書**: `kids_english_rpg_pronunciation_spec.md`
- **Web Speech API**: https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API
- **Prisma Docs**: https://www.prisma.io/docs
- **React Docs**: https://react.dev
- **Framer Motion**: https://www.framer.com/motion

---

このドキュメントは MVP 開発のロードマップであり、進捗に応じて随時更新する。
