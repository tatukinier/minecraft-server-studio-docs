# Minecraft Server Studio

An independent Windows desktop project for people running Minecraft: Java Edition servers. The interface is in Japanese. This repository contains a project overview and a static website. The application and its source code are private.

[日本語の概要](#日本語の概要) · [Website file](./index.html)

## A server owner's workflow

1. **Create a server.** Set up a separate Vanilla or Forge profile, select Java and memory settings, or start from a Forge modpack profile ZIP. The owner reviews the Minecraft EULA before starting a server.
2. **Review the pack.** Check the Minecraft and Forge versions, mod dependencies and files that need review. A client pack may contain mods that do not belong on a dedicated server. Uncertain files require a decision.
3. **Run and maintain.** Start and stop the server, inspect the console, schedule restarts, and back up or restore a profile. The management engine runs independently of the desktop window. A server on a second Windows PC can be managed remotely.

The current preview focuses on Windows 11 x64, Minecraft 1.20.1, Java 17 and Forge 47.4.10 or 47.4.28. Compatibility depends on the selected mods and their versions.

## Proposed CurseForge API use

The integration is in development. Tests so far use mock responses. Live API access requires approval.

| Owner action | Intended use |
| --- | --- |
| Search for a mod or modpack | Locate projects for the selected game version and loader, with links to the author's project page. |
| Import a pack | Match manifest references to specific files and review dependencies and availability. |
| Check for updates | Compare installed mods with compatible releases at the owner's request. |
| Install a file | Respect the author's distribution preferences. Only download eligible files through permitted links. Direct the owner to the official project page if automatic download is unavailable. |

The project does not operate a public file mirror. No monetization is planned. There are no installers, mod files, worlds, or API credentials in this repository.

## 日本語の概要

Minecraft Server Studio は Windows 11 向けの非公式サーバー管理アプリです。このリポジトリでは紹介資料とウェブページのみを公開しています。アプリ本体とソースコードは非公開です。

- **構築**　Vanilla や Forge のサーバーを個別に作成し、Forge 用のプロファイル ZIP から構成を読み込めます。初回起動には利用者の EULA 確認と同意が必要です。
- **MOD の確認**　依存関係を確認し、サーバー側で必要か判断できないファイルは利用者が確認します。
- **運営**　コンソールの確認、再起動の予約、バックアップと復元、別の Windows PC にあるサーバーの管理に対応します。

CurseForge API との連携は開発中です。現在の検証には模擬応答を使用しています。作者の配布設定を尊重し、自動取得できない場合は公式プロジェクトページを案内します。収益化の予定はありません。

---

This is an unofficial project. It is not approved by or associated with Mojang or Microsoft. It is independent of Minecraft Forge, CurseForge and Overwolf.
