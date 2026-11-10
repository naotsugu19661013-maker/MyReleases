# MyReleases

公開リリースと関連資料を管理・配布するリポジトリです。

## 管理対象

- **X-Cursor**: Windows向けのマウスカーソル視認性向上アプリケーション。
- **VoiceClick**: カーソル位置のUIテキストを読み上げるWindowsアプリケーション。
- **文書作成用スキル**: 上流ソフトウェア文書の作成・改訂・監査に使用するスキルと参照資料。

## ファイル案内

- [文書案内・現在有効な正本](docs/00_管理/README.md)
- [software-upstream-documents スキル改善方針書 v1.0（承認済み・正式版）](docs/20_設計/software-upstream-documents_スキル改善方針書_v1.0.md)
- [文書作成用スキル](artifacts/software-upstream-documents/SKILL.md)
- [GitHub Release公開用スキル](.agents/skills/publish-github-release/SKILL.md)

## Gitの管理範囲

`artifacts` 配下で追跡するのは、`artifacts/software-upstream-documents/` とその配下のファイルだけです。それ以外のファイルとフォルダーは手元の参照用とし、[.gitignore](.gitignore)でコミット対象から除外します。参照用ファイルは、新しくクローンした環境には含まれません。

`docs/` の管理文書と `.agents/` の公開用スキルは、引き続きGitで管理します。追跡を解除した参照資料の過去の内容は、Git履歴から確認できます。

## アプリケーションの配布

公開済みの配布ファイルは [GitHub Releases](https://github.com/naotsugu19661013-maker/MyReleases/releases) から確認できます。アプリケーションのZIPや実行ファイルは、GitHub Releaseの添付ファイルとして管理します。

### VoiceClick v1.00

- [リリース情報](https://github.com/naotsugu19661013-maker/MyReleases/releases/tag/voiceclick-v1.00)
- [配布ZIP: VoiceClick_v1.00.zip](https://github.com/naotsugu19661013-maker/MyReleases/releases/download/voiceclick-v1.00/VoiceClick_v1.00.zip)
- SHA-256: `D3111423DCDD6BB5D860F573FCFC03918DEB70F749C850E63ACE37EF5EFE2364`

### X-Cursor v1.2.0

- [リリース情報](https://github.com/naotsugu19661013-maker/MyReleases/releases/tag/x-cursor-v1.2.0)
- [配布ZIP: X-Cursor_v1.2.0_win-x64_portable.zip](https://github.com/naotsugu19661013-maker/MyReleases/releases/download/x-cursor-v1.2.0/X-Cursor_v1.2.0_win-x64_portable.zip)
- SHA-256: `D8E0F78D4A7C75FE89E8A7D02E6DFE56F62D0AFF4F72B454D101B9D11D0B5B45`
