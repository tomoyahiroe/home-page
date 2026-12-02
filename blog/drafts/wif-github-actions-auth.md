---
title: google-github-actions/auth は何をしているのか
date: "2026-12-XX"
author: tomoyahiroe
---

% 下書き。公開するときは blog/2026/ に移し、date を埋め、前編からリンクを貼る。
% API 名・環境変数名は google-github-actions/auth のソースで確認すること。

% TODO: 導入。前編（5分で分かる Workload Identity Federation）へのリンクと、この記事で扱う範囲

## 全体像

% TODO: 3つのステップを図かリストで
% 1. GitHub から OIDC の ID トークンをもらう
% 2. STS で ID トークンを federated token に交換する
% 3. federated token でサービスアカウントのアクセストークンを取得する

## ステップ1: GitHub から ID トークンをもらう

% TODO: permissions の id-token: write → ACTIONS_ID_TOKEN_REQUEST_URL / ACTIONS_ID_TOKEN_REQUEST_TOKEN
% TODO: デコードした ID トークンの例（iss, aud, sub, repository, ref, exp）。「どのワークフローか」を証明する部分

## ステップ2: STS で検証して交換する

% TODO: sts.googleapis.com/v1/token へのリクエスト（grant_type=urn:ietf:params:oauth:grant-type:token-exchange）
% TODO: STS が検証すること（JWKS で署名、iss / aud / exp）
% TODO: 属性マッピングと属性条件 = 特定のワークフローにだけトークンを与える仕組み

## ステップ3: サービスアカウントの権限を借りる

% TODO: service_account + token_format: access_token → IAM Credentials API の generateAccessToken
% TODO: token_format を指定しない場合（認証情報ファイル + GOOGLE_APPLICATION_CREDENTIALS）

## まとめ

% TODO: OIDC で身元を証明 → Token Exchange で交換 → impersonation で権限を得る
% TODO: 属性条件を ref や environment で絞ることで、悪意のあるコードのリスクを減らせる
