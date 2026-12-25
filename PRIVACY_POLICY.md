# プライバシーポリシー / Privacy Policy

最終更新日 / Last Updated: 2026-12-26  
開発者 / Developer: uchumik  
連絡先 / Contact: uchumik.cm@gmail.com  
対象ソフトウェア / Covered Software:
- **DiskRescue**（製品版・無料体験版 / Full & Free Trial Editions）
- **Integrated Media Viewer**
- **Hikae**

---

## 日本語（Japanese）

### 1. 基本方針
開発者は、利用者のプライバシーを最大限に尊重します。対象ソフトウェアは、利用者の個人情報、ファイル内容、ドライブ情報、閲覧履歴、利用統計（テレメトリ）、クラッシュレポートを外部サーバーへ収集・送信しません。

### 2. ソフトウェアが収集する情報
- **収集する個人情報：なし**
- **アプリケーションによるネットワーク通信：** DiskRescue と Integrated Media Viewer は通信しません。Hikae は、利用者が明示的に開始した場合に限り GitHub から libimobiledevice ツールを HTTPS でダウンロードし、SHA-256 を検証します。
  - **DiskRescue**：アプリケーションはネットワーク通信を行いません（ヘルプメニューから利用者が明示的に外部のガイドページを開く操作を除く）。設定や履歴をレジストリやファイルへ保存せず、書き込むのは利用者が指定した復元先への復元ファイルと復元レポートのみです。
  - **Integrated Media Viewer**：画像・動画・書庫・Flash（SWF）の閲覧および AI 超解像はすべて手元の PC 内で完結します。Flash（SWF）再生エンジン（Ruffle）はネットワーク接続を遮断しています。表示設定はレジストリ（`HKEY_CURRENT_USER\Software\IntegratedMediaViewer`）に、サムネイルキャッシュおよび SWF セーブデータは `%LOCALAPPDATA%\Integrated Media Viewer` にのみローカル保存されます。
  - **Hikae**：バックアップ、復元、ファイルの取り出しなどのデータ処理は PC 上で行います。唯一のネットワークアクセスは、利用者がダウンロードを選択した場合の GitHub からの HTTPS による libimobiledevice ツール取得で、セットアップ前に SHA-256 を検証します。

### 3. 販売プラットフォームによる決済情報
BOOTH、Microsoft Store、Lemon Squeezy、Gumroad 等の外部販売プラットフォームを通じてご購入いただく場合、決済・領収書発行等に伴う個人情報は各プラットフォーム事業者のプライバシーポリシーに従って管理されます。開発者がクレジットカード番号等の決済情報を直接取得・保持することはありません。

### 3-2. 販売ページのアクセス解析
開発者は、販売ページ（BOOTH）の閲覧状況を把握して改善するため、Google LLC の「Google アナリティクス」を使用しています。これは販売ページ上でのみ動作し、閲覧されたページ、おおよその地域、使用された端末やブラウザ、どのリンクから来たかといった情報が、Cookie 等を通じて匿名の統計として収集されます。この情報には、氏名やメールアドレスなどの個人を直接特定する情報は含まれません。収集されたデータの扱いは、Google のプライバシーポリシー（https://policies.google.com/privacy）に従います。Cookie は、ブラウザの設定で無効にできます。
**対象ソフトウェア本体は、これまでどおり、ネットワーク通信を行いません。** この節は、ソフトウェア本体ではなく、販売ページの閲覧にのみ関係します。

### 4. サポート時のお問い合わせ情報
不具合報告やサポートのご連絡をいただいた場合、ご提供いただいたメールアドレスおよびお問い合わせ内容は、サポート対応および品質改善の目的のみに使用し、法令に基づく場合を除き第三者へ提供しません。

### 5. お問い合わせ窓口
プライバシーに関するお問い合わせは、各販売ページの問い合わせ窓口、または開発者連絡先までご連絡ください。

---

## English

### 1. Overview
The Developer respects your privacy. The covered software does not collect, track, store remotely, or transmit personal information, file contents, drive metadata, browsing history, analytics/telemetry, or crash reports.

### 2. Data Collection & Network Activity
- **Personal data collected:** None.
- **Application network communication:** DiskRescue and Integrated Media Viewer do not communicate over the network. Hikae makes one optional network access: when you explicitly choose to download the libimobiledevice tools, it downloads them from GitHub over HTTPS and verifies their SHA-256 before setup.
  - **DiskRescue** does not perform network communication (except when you explicitly click a link in the Help menu to open documentation in your browser). It writes no registry keys or configuration files; it writes only recovered files and the recovery report to the destination folder you choose.
  - **Integrated Media Viewer** processes all images, videos, archives, Flash (SWF) content, and AI super-resolution locally on your PC. SWF network access is disabled. Display preferences are stored locally in the Windows Registry (`HKEY_CURRENT_USER\Software\IntegratedMediaViewer`), and thumbnail caches / SWF local saves are stored locally under `%LOCALAPPDATA%\Integrated Media Viewer`.
  - **Hikae** processes backups, restores, and file extraction on your PC. Its only network access is the optional, user-initiated download of libimobiledevice tools from GitHub over HTTPS; it verifies their SHA-256 before setup.

### 3. Store & Payment Processors
When you purchase the software through third-party storefronts (such as BOOTH, Microsoft Store, Lemon Squeezy, or Gumroad), payment processing and billing data are handled under each platform's own privacy policy. The Developer never receives or stores your credit card details.

### 3-2. Store page analytics
To understand how the store pages are viewed and to improve them, the Developer uses Google Analytics (Google LLC) on the store page (BOOTH). It runs only on the store page. Information such as the pages viewed, approximate region, device and browser type, and the referring link may be collected as anonymous statistics through cookies and similar technologies. It does not include directly identifying information such as your name or email address. Google handles this data under its Privacy Policy (https://policies.google.com/privacy). You can disable cookies in your browser settings.
**The covered software itself still performs no network communication.** This section concerns only the viewing of the store page, not the software.

### 4. Support Communications
If you contact the Developer for technical support, your email address and inquiry details are used solely to respond to your request and improve the software, and will not be shared with third parties except as required by law.

### 5. Contact
For privacy inquiries, please contact the Developer via the support channel listed on the official store page.
