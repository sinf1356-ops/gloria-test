# 🏥 Gloria Care-Report Bot

![status](https://img.shields.io/badge/status-active-brightgreen)
![license](https://img.shields.io/badge/license-MIT-blue)

5事業所の日報・申し送りを自動集計するツールです。

## 目次
- [特徴](#特徴)
- [仕組み](#仕組み)
- [対象施設](#対象施設)
- [よくある質問](#よくある質問)

## 特徴
- 📋 日報をNotionに自動登録
- 🔔 委員会の期日をリマインド
- 📊 月次レポートを自動生成

## 仕組み
```mermaid
flowchart LR
    A[日報入力] --> B[自動集計]
    B --> C[月次レポート]
    C --> D[社長報告]
