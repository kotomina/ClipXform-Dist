## v1.0.15 (2026-12-17)

- 「画像からテキストを抽出」で、日本語の文字間に入る不要な空白を補正しました。入力にある必要な空白、英単語の区切り、検出された行の改行を保持します（#20）。

### 更新

Windows 11 x64向けのMSIです。既存の設定・履歴を引き継ぎます。.NET Desktop RuntimeとWebView2は不要です。v1.0.3～v1.0.5でアプリ内更新に失敗する場合は、この版のMSIで手動更新してください。

## v1.0.14 (2026-12-16)

- ホームでHTMLの見出し、段落、強調、リストを表示できるようにしました。「ソース」で元のHTMLに切り替えられます。プレビュー内でスクリプトの実行や外部ファイルの読込は行いません（#19）。
- 履歴の行メニューから削除確認を開くと、キャンセルに初期フォーカスが入るよう修正しました。
- 定型文の編集を保存した後、編集した行へフォーカスを戻す処理を修正しました。

### 更新

Windows 11 x64向けのMSIです。既存の設定・履歴を引き継ぎます。.NET Desktop RuntimeとWebView2は不要です。v1.0.3～v1.0.5でアプリ内更新に失敗する場合は、この版のMSIで手動更新してください。

マウスでフォーカスを移した際のアラート音（#15）は引き続き調査中です。

## v1.0.13 (2026-11-08)

- 一般設定に「履歴・定型文の検索内容を保持する」を追加しました。既定はONです。OFFでは画面を開き直す際に検索欄と絞り込みを解除し、定型文のグループは維持します（#18）。
- サイドバー、コンパクトメニュー、コマンドパレット、ホットキー、トレイから履歴・定型文を開く際の検索欄フォーカスを統一しました。同じ画面の再選択にも適用し、別のダイアログの入力先は維持します。
- コマンドパレットのキーボード選択で、選択行全体へ表示が追従するよう修正しました。上下移動、Home/End、折り返し、絞り込み、再表示、サイズ変更と、ホイール後の同じ先頭・末尾の再選択を対象とします（#17）。
- コマンドパレットでホイール操作後の表示範囲が元へ戻る場合に対処しました。

### 既知の未解決事項

マウスでフォーカスを移した際のアラート音（#15）は未解決です。一部の検索欄入力条件と確認ダイアログ中の背景ホイールも継続調査します。

### 更新

Windows 11 x64向けの従来MSIです。既存の設定・履歴を引き継ぎ、.NET／WebView2は不要です。v1.0.3～v1.0.5でアプリ内更新に失敗する場合は、このリリースのMSIを手動で実行してください。v1.0.12は未公開のため、v1.0.11からの累積更新です。

## v1.0.11 (2026-10-29)

- コンパクトメニューを開いたまま画面を呼び出した際や、コマンドパレット・ヘルプ・通常幅への切替時に、メニューが残留する問題を修正しました（#16）。
- コンパクトメニューに適用済みのホットキーを表示しました。未割当時は補助表示を省略します（#16）。
- タイトルバーにコンパクトなコマンドパレット起動ボタンを追加しました（#16）。
- 主ウィンドウの全周枠線とWindowsの角丸ヒントを追加しました。角丸はOSの対応とウィンドウ状態に従います（#16）。

### 既知の未解決事項

マウスでフォーカスを移した際のアラート音（#15）は未解決です。一部の検索欄入力条件と確認ダイアログ中の背景ホイールも継続調査します。

### 更新

Windows 11 x64向けの従来MSIです。既存の設定・履歴を引き継ぎ、.NET／WebView2は不要です。v1.0.3～v1.0.5でアプリ内更新に失敗する場合は、このリリースのMSIを手動で実行してください。

## v1.0.10 (2026-10-25)

- 履歴一覧の本文上でマウスホイールが効かず、スクロールバー上では操作できる問題を修正しました（#13）。内部にShiftキーの状態が残った場合も、縦ホイールで一覧を移動できます。

### 既知の問題

- マウスでフォーカスを移した際にアラート音が鳴る問題（#15）は未解決です。
- 履歴の行メニューを閉じて再表示した後や、余白から検索欄をクリックした場合の入力には、調査中の条件があります。
- 履歴の確認ダイアログ表示中に、背景の一覧がホイールで動く場合があります。

### 動作環境・更新

Windows 11 x64対応のRust native版です。.NET Desktop RuntimeとWebView2の追加導入は不要です。MSIで既存の設定・履歴を保持して更新できます。

v1.0.3～v1.0.5でアプリ内更新が失敗する場合は、公開MSIをダウンロードして手動実行してください。

## v1.0.9 (2026-10-24)

- アプリ起動後、ホットキーで履歴を呼び出した直後にDownキーで選択を移動できない問題を修正しました。Upを押した後もDownで移動できます。
- 履歴検索欄のUp/Downは、Ctrl・Shift・Altが押された状態でも履歴選択を移動します。

### 既知の問題

- マウスでフォーカスを移した際にアラート音が鳴る問題（#15）は未解決です。再現条件の調査を継続します。

### 動作環境・更新

Windows 11 x64対応のRust native版です。.NET Desktop RuntimeとWebView2の追加導入は不要です。MSIで既存の設定・履歴を保持して更新できます。

v1.0.3～v1.0.5でアプリ内更新が失敗する場合は、公開MSIをダウンロードして手動実行してください。

## v1.0.8 (2026-10-24)

- ウィンドウの位置と手動リサイズ後のサイズを保存し、再起動時に復元します。最大化・最小化時は通常の位置とサイズを保持します。
- 履歴・定型文の行メニューを開いたまま画面を隠すと、再表示後に入力できなくなる問題を修正しました。履歴の削除・全消去確認を閉じた後、矢印キーで選択を移動できなくなる問題も修正しました。
- ホットキー競合などで起動を完了できない場合、日本語の説明とエラーコードを表示します。
- テキストプレビューを改行を保った全文表示にし、小さい文字画像のWindows OCR認識を改善しました。カスタムAI変換の用途別同意と元入力からの再開を修正しました。
- 設定ファイルの同時読取り中の保存失敗と、画面再表示時の描画欠けを修正しました。native UIの内部構成も整理しました。

### 既知の問題

- マウスでフォーカスを移した際にアラート音が鳴る問題（#15）は未解決です。再現条件の調査を継続します。

### 動作環境・更新

Windows 11 x64対応のRust native版です。.NET Desktop RuntimeとWebView2の追加導入は不要です。MSIで既存の設定・履歴を保持して更新できます。

v1.0.3～v1.0.5でアプリ内更新が失敗する場合は、公開MSIをダウンロードして手動実行してください。

## v1.0.7 (2026-10-14)

- AI設定のモデル候補を公式の提供状況に合わせて更新しました。廃止済み・終了予定・利用可否未確認・保存中のモデルや一覧取得失敗を区別し、GeminiとAnthropicのページ送りを修正しました。
- Vertex AIに`gemini-3.8-flash`を追加し、廃止済み候補を除外しました。候補の注記をモデルIDへ混入させずに保存します。
- 新規Gemini・Anthropic設定の初期モデルとOpenAI画像生成の対応モデルを更新し、Ollamaの生成能力を確認するようにしました。保存済みモデルIDは自動変更しません。
- OpenAIの正常なテキスト応答に追加されるメタデータを受理し、HTTP 200でも変換が失敗する問題を修正しました。
- AIセットアップ画面を閉じた後の親画面への復帰順序を修正し、マクロメッセージ画面の終了時に起こる借用競合を防ぎました。

### 動作環境・更新

Windows 11 x64対応のRust native版です。.NET Desktop RuntimeとWebView2の追加導入は不要です。MSIで既存の設定・履歴を保持して更新できます。

v1.0.3～v1.0.5でアプリ内更新が失敗する場合は、公開MSIをダウンロードして手動実行してください。

## v1.0.6 (2026-10-03)

- アプリ内更新で正常な更新情報・MSIの取得を拒否するTLS終了処理を修正しました。
- Smart Actionsの送信同意・有効化・新しいクリップボードからの推薦を接続し、設定変更・撤回時に古い処理を取り消します。
- AI同意を表示した送信先・目的に固定し、設定変更後の古い確認から未表示の送信先へ同意が保存される問題を修正しました。
- AI設定保存直後の変換候補、同意画面のEscape、セットアップ画面を開いた状態での終了、保存失敗時の既存分析状態を修正しました。
- セットアップ画面を閉じた直後、マウスを動かさないとクリックやホイールが正しく処理されない問題を修正しました。
- 定型文入力・編集・削除、履歴削除、マクロ承認などの確認画面で、Escapeキーによる取消が届かない問題を修正しました。
- マクロのAI生成で目的別の送信同意を取得できず生成に失敗する問題を修正し、送信先・指示内容の確認後に生成を続行します。
- 定型文のコピー後に変換画面の内容と形式別候補が古いまま残る問題を修正しました。
- Windows OCRの繰返し認識、スタートアップ登録の文字列読取、上級マクロの起動・取消処理を修正しました。
- 全UIイベント・実装コードの検証台帳を追加し、実OS・製品接続点の追加試験とカバレッジ計測を導入しました。計測範囲と未検証項目を監査記録に明記します。

### v1.0.3～v1.0.5からの更新

旧版の取得処理自体に不具合があるため、アプリ内更新が失敗する場合は、このリリースのClipXform.Installer.msiをダウンロードして手動で実行してください。既存の設定・履歴を保持する更新方式です。

## v1.0.5 (2026-10-03)

- アプリの表示フォントを変更できるようにしました。既定はCascadia Monoです。
- フォント選択は手入力と一覧選択に対応し、入力に応じて候補を絞り込みます。確定した設定は自動保存され、再起動後も保持されます。
- 変換メニューをコンパクトにし、見出し・本文・補足の文字サイズと余白を整理しました。
- 履歴の「ピン留め以外を消去」ボタンを通常色へ変更しました。
- 設定画面に「一般・AI・マクロ」の移動ナビを追加し、詳しい説明を折りたためるようにしました。
- 保存状態と入力エラーを、設定画面上部で確認できるようにしました。

## v1.0.4 (2026-10-01)

- 旧版から移行したカスタムAIコマンドを設定から編集・削除できるよう修正しました。編集内容と削除状態は再起動後も保持し、元の設定と移行証跡は維持します。
- 起動直後は画面を非表示で通知領域に常駐し、設定済みショートカットで画面を表示できることを情報通知する従来の動作に戻しました。ホットキー・通知領域・二重起動で画面を表示できます。

## v1.0.3 (2026-10-01)

- AI送信の同意を利用目的ごとに保持し、別のAIコマンドへ同意した後も確認済みコマンドで再確認を繰り返さないようにしました。
- 履歴で「コピーして閉じる」を実行後、ホットキーで変換画面を開いても古い内容が表示される問題を修正しました。
- 履歴画像の保存マクロで大きなPNGを扱えるようにし、保存後の処理が期限切れになる問題を修正しました。マクロ全体の期限は30秒です。
- 履歴・定型文の検索欄フォーカス、上下キーとスクロール追従、Enter／Ctrl+Enter、履歴画像と日本語本文の表示を修正しました。
- コンパクトメニューを左上のハンバーガーアイコンに整理し、履歴メニューのショートカット表示を復元しました。
- 旧版から移行したマクロの名前と有効状態を引き継ぎ、外部操作の確認を定義ごとの初回に限定しました。画像専用マクロと対応可能な旧画像AIコマンドも入力形式に応じて表示します。

## v1.0.2 (2026-09-30)

- 履歴・定型文を開いた際の検索欄フォーカス、履歴の上下キー操作とスクロール追従、Enter／Ctrl+Enter操作を修正しました。
- 履歴の画像表示と日本語本文の文字切れを改善しました。
- コンパクトメニューを左上のハンバーガーアイコンに整理し、履歴メニューのショートカット表示を復元しました。変換画面に表示されていた実行不能な項目も除去しました。
- 旧版から移行した対応マクロの名前・有効状態を引き継ぎ、移行時の再レビューなしで利用できるようにしました。外部操作を伴うマクロの実行確認は定義ごとの初回のみとし、定義変更や承認取消時には再確認します。
- 画像専用マクロは画像のときだけ変換メニューへ表示し、対応可能な旧画像AIコマンドが要レビューのまま残る問題を修正しました。

## v1.0.1 (2026-09-26)

- .NET版から移行した履歴、ピン、定型文、AI・マクロ定義を欠落なく保持するよう互換処理を修正しました。
- 履歴一覧で選択した項目とは別の古い履歴が変換画面へ送られる問題を修正しました。
- 履歴本文の文字切れ、グローバルホットキーでの前面化、AI送信同意と旧変換ピンIDの移行を修正しました。
- Vertex AI Express Modeの認証、Gemini要求の`role`、chunked応答、thinkingメタデータへの対応を修正し、保存済み設定によるAI変換を復旧しました。

## v1.0.0 (2026-09-24)

- 製品をRust stable MSVC＋Slint FluentによるWindows native applicationへ完全移行しました。
- 旧.NET 0.17.27とRust 0.17.28から、同一UpgradeCodeのMSIで更新できます。設定、履歴、定型文、DPAPIで保護したcredentialを維持します。
- クリップボード監視、変換、履歴、定型文、マクロ、AI設定、常駐・tray操作をnative実装へ統合し、.NET Desktop RuntimeとWebView2を製品実行時依存から除外しました。
- 履歴・画像・ツールチップ・キーボード操作とWindows clipboard形式の互換性を改善しました。

## v0.17.28 (2026-09-07)

- 製品buildをCargo/Rust nativeへ切り替え、従来MSIと`autoupdate.xml`による更新を維持します。GitHub ReleaseはMSI、Vectorはbundled EXEとreadmeのZIPです。
- 同一UpgradeCodeのMSI更新とRust初回起動時の非破壊移行により、既存のhistory、snippet、settings、credentialを保持します。

## v0.17.27 (2026-07-28)

### グローバルホットキー設定
- コマンドパレットのグローバルホットキー（既定 `Ctrl + Shift + P`）を設定画面から変更できるようにしました。
- コマンドパレットを含む全グローバルホットキーは、設定を空にすることで無効化できます。変更はアプリ再起動後に反映されます。
- ショートカットヘルプには固定値ではなく、現在保存されているホットキーまたは「未設定」を表示します。
- Visual Studio Codeなど同じショートカットを使う他アプリとの競合を回避できます。

## v0.17.26 (2026-07-27)

### マクロ外部コマンドの上級者モード
- `process.runAdvanced(...)`を追加し、現在のWindows利用者権限でCLIを実行して終了コード、標準出力、timeoutを扱えるようにしました。
- `process.openAdvanced(...)`を追加し、Windowsの関連付けを使ったURL、ショートカット、文書ファイル等の起動を選択できるようにしました。このAPIは起動受付だけを返し、関連付け先の終了や出力は追跡しません。
- 上級者モードは設定画面で明示的に有効化し、各マクロ定義を初回実行時に確認します。定義変更、モード変更、全体OFFでは保存済み承認を再利用しません。

### セキュリティと信頼性
- 従来の安全モード`process.run(...)`は、OS隔離が完成するまで引き続き実行を拒否します。上級者モードへ自動的に切り替わることはありません。
- global consentとマクロ定義承認をDPAPIで保護し、設定の手編集、保護データ破損、承認hash・mode・epoch不一致をfail closedで拒否します。
- 1要求ごとの短命broker、request hash、nonce、有効期限、出力上限、timeout、kill-on-close Jobを追加しました。
- 無効化、個別取消、全取消、緊急停止と同時に実行要求が発生しても、失効前の承認ですり抜けないようにしました。
- 上級者モードはsandboxではなく現在利用者と同じ権限で動くことを、設定画面と承認画面に明示します。

## v0.17.25 (2026-07-27)

### セキュリティと信頼性
- クリップボードへの書き込み完了後だけ自動貼り付けを行うようにし、失敗時の誤動作を防止しました。
- AIスマートアクションで、送信先プロバイダーとエンドポイントに対する明示同意を必須化しました。
- マクロHTTP通信を検査済みIPへ固定し、プロキシ、DNS切替、危険なヘッダー、過大な応答を拒否します。
- 設定、履歴、定型文を原子的に保存し、一時ファイルと履歴画像の所有範囲を厳格化しました。
- 安全な隔離機構が導入されるまで、マクロからの外部コマンド実行を一時停止しました。

### 改善
- 主要画面、ダイアログ、コンテキストメニューのキーボード操作とアクセシビリティ情報を改善しました。
- UIテストを実ユーザーデータ、OSクリップボード、既存プロセスから隔離しました。
- インストーラー、更新XML、ZIP、リリースノートの版とSHA-256を機械検証するようにしました。

## v0.17.24 (2026-06-07)

### 新機能 (Features)
- **マクロの保存先選択ダイアログ**: JavaScript マクロで `ui.saveFile(...)` と `ui.selectFolder(...)` を使い、実行時に Windows の保存先ファイル / フォルダ選択ダイアログから出力先を指定できるようにしました。
- **特権マクロのコマンド許可追加**: 未登録の `process.run(...)` 実行確認から、対象コマンドを許可済みコマンドへ追加して次回以降の確認を省略できるようにしました。

### 改善 (Improved)
- **OS コモン UI の整理**: マクロから扱う OS コモン UI の棚卸しを行い、保存先指定を host API として提供し、任意ファイル読み取りや印刷などは安全設計が必要なため保留 / 対象外として整理しました。

## v0.17.23 (2026-05-24)

### 改善 (Improved)
- **画像履歴の省メモリ化**: 画像ファイルの重複判定で全バイトを一括読み込みせず、サイズ確認とチャンク比較で判定するようにしました。
- **一時ファイル整理の効率化**: 一時ディレクトリのサイズ確認と削除対象選定でファイル列挙結果を使い回し、クリーンアップ時の重複走査を減らしました。

## v0.17.22 (2026-05-24)

### 改善 (Improved)
- **クイックアクション・ウィジェットのプレビュー化**: クリップボード更新時のウィジェットをアプリアイコン表示から、コピー内容の簡易プレビュー表示へ変更しました。
- **画像コピー時の表示改善**: 画像コピー時は縮小サムネイルを表示し、アプリアイコンと重ならないようにしました。
- **ウィジェット表示設定の追加**: 設定画面からウィジェットの幅、高さ、表示時間を変更できるようにしました。

## v0.17.21 (2026-05-24)

### 修正 (Fixed)
- **履歴メニューの操作整理**: 履歴画面で `Enter` と右クリックメニュー先頭項目の動作を「コピーして閉じる」に統一しました。コピーして変換画面へ移動する操作は「変換画面へ送る」と `Ctrl + Enter` に分離し、用途が重複する「コピーのみ」は右クリックメニューから外しました。

## v0.17.20 (2026-05-23)

### 改善 (Improved)
- **変換画面のキーボード操作改善**: 操作メニューへ `Alt + M` で直接フォーカスし、矢印キー、`Home` / `End`、`Enter`、`1`～`9`、`P` で選択・実行・ピン留めを完結できるようにしました。
- **ショートカットヘルプの整理**: `Shift + ?` の一覧を画面別に切り替え、項目が増えても下部までスクロールして確認できるようにしました。
- **一時UIの状態リセット**: アプリを再表示した際に、ショートカットヘルプやコマンドパレットが開いたまま残らないようにしました。

## v0.17.19 (2026-05-23)

### 新機能 (Features)
- **Vertex AI の Gemini 3.5 Flash 候補追加**: Vertex AI / Gemini Enterprise Agent Platform で利用するモデル ID として `gemini-3.5-flash` を設定画面の Gemini モデル候補に追加しました。

## v0.17.18 (2026-05-22)

### 新機能 (Features)
- **画面キャプチャ連携**: コマンドパレットから Windows の画面切り取りを起動し、取得された画像に対して画像向け変換や `Image` 入力マクロをすぐ実行できるようにしました。
- **クイックアクション・ウィジェットの形式別表示**: テキスト、画像、ファイルパスのどのクリップボード形式でウィジェットを表示するかを設定できるようにしました。

### 改善 (Improved)
- **履歴・定型文の再表示時リセット**: 履歴画面と定型文画面を再表示したとき、前回の検索語、選択位置、スクロール位置を保持せず、検索欄へフォーカスする初期状態に戻すようにしました。
- **キャプチャ後処理のマクロ委譲**: 画面キャプチャ自体は Windows / 外部アプリに委譲し、保存・命名・OCR などの後処理は画像変換やマクロで拡張できる設計に整理しました。

### 修正 (Fixed)
- **ページ再表示時の URI 例外修正**: 履歴・定型文画面の初期化処理で相対 URI を扱った場合に `ToBaseRelativePath` 例外が出る問題を修正しました。
- **設定説明の整合**: クイックアクション・ウィジェットの設定文言を、実際の表示条件に合わせて更新しました。

## v0.17.17 (2026-05-14)

### 新機能 (Features)
- **マクロの入力形式選択**: JavaScript マクロごとに `Text` / `HTML` / `Image` / `FilePaths` の適用対象を選択できるようにしました。
- **クリップボード形式判定 API**: `clip.formats()`, `clip.hasFormat(...)`, `clip.readHtml()`, `clip.readImageFile()`, `clip.readFilePaths()` を追加しました。
- **画像保存 API**: `clip.saveImage(path)` を追加し、画像保存のために `xcopy` などの外部コマンドを使わずに済むようにしました。

### 修正 (Fixed)
- **マクロ編集時の入力形式復元**: 保存済みマクロを再編集した際に「適用するデータタイプ」が `Text` に戻る問題を修正しました。
- **画像入力の抽象化**: `clip.readImageFile()` がメモリ上の画像でも一時 PNG を作成してパスを返すようにし、マクロ作者が内部保持形式を意識しなくてよいようにしました。
- **インストーラー生成の安定化**: Visual Studio 検出時の `vswhere` JSON 出力を UTF-8 として扱い、環境依存の文字化けでリリースビルドが失敗する問題を修正しました。

## v0.17.16 (2026-05-13)

### 新機能 (Features)
- **クリップボード・マクロ (v1)**: JavaScript ベースのマクロ機能を追加しました。クリップボードのテキストを入力に、既存変換、AI 呼び出し、ファイル書き込み、ブラウザ起動、外部コマンド実行、HTTP 通信を 1 本のスクリプトとして扱えます。
- **Host API リファレンス同梱**: マクロ画面から参照できる host API リファレンスをアプリ内に同梱しました。

### 改善 (Improved)
- **AI マクロ生成の安定化**: AI 生成プロンプトを JavaScript 前提に刷新し、`async` / `await` や `async IIFE` を返しても同期 host API 形式へ正規化するよう改善しました。
- **入力チェックと保存確認の強化**: 保存前に JavaScript 構文・必要 capability を検証し、AI 利用、ファイル書き込み、外部コマンド実行、通信を含む場合は使用 host API とリスク理由を明示して確認するようにしました。
- **特権マクロ運用の明確化**: `process.run` / `net.fetch` の allowlist、ワイルドカード、`regex:` 正規表現、都度確認フローを整備しました。

## v0.17.15 (2026-05-10)

### 修正 (Fixed)
- **Vertex AI の Gemini フォールバック安定化**: Vertex AI API key 利用時は Gemini の一覧 API 呼び出しをスキップし、設定画面表示時の 403 や遅延待ち、不要ログを回避するよう修正しました。
- **Ollama 設定画面の切り替え回帰修正**: 保存済み Base URL がある環境で設定画面内から Ollama に切り替えた直後にもモデル候補を再取得し、ドロップダウンが空のままになる問題を修正しました。
- **画面遷移時のメモリリーク修正**: 設定・履歴・定型文・変換画面で `DotNetObjectReference` を明示破棄し、繰り返し遷移時に JS 連携用参照が残る問題を修正しました。

## v0.17.14 (2026-05-07)

### 修正 (Fixed)
- **Vertex AI の Gemini 実行修正**: `generateContent` リクエストに `role=user` を付与し、画像OCRやテキスト生成で `Please use a valid role: user.` が返る問題を修正しました。
- **Vertex AI のモデル候補更新**: モデル一覧取得に失敗した場合でも、Gemini 2.5 / 2.0 に加えて Gemini 3 系 Preview を候補表示するよう改善しました。
- **設定画面の安定性向上**: Ollama を使っていない構成では `localhost:11434` への不要なモデル取得を止め、接続拒否時も静かにフォールバックするよう改善しました。

## v0.17.13 (2026-05-06)

### 追加 (Added)
- **Gemini の Vertex AI API key 対応**: Gemini 設定で `Gemini Developer API` と `Vertex AI` の接続先を切り替えられるようにし、Vertex AI の API key でも画像OCRやテキスト生成を利用できるようにしました。

### 改善 (Improved)
- **Gemini セットアップ導線の明確化**: 設定画面とセットアップウィザードで、接続先に応じて `Google AI Studio` と `Vertex AI` の適切なキー取得先を案内するよう改善しました。

## v0.17.12 (2026-05-06)

### 改善 (Improved)
- **AI モデル選択の統一**: Gemini に加えて OpenAI / Anthropic / Ollama でも利用可能なモデル候補を自動取得し、取得失敗時は従来どおり手入力へフォールバックするよう改善しました。

## v0.17.11 (2026-05-04)

### 修正 (Fixed)
- **Gemini モデル一覧取得の改善**: 設定画面の Gemini モデル取得で `models.list` のページングに対応し、`generateContent` 非対応モデルを候補から除外するよう修正しました。

## v0.17.10 (2026-03-17)

### 修正 (Fixed)
- **アップデート失敗の修正**: 0.17.9 インストーラーで発生していた「別のバージョンの製品が既にインストールされています」エラーを解消し、既存環境から正常に更新できるように修正しました。

### 内部変更 (Internal)
- **リリース検証の追加**: インストーラーバージョン更新時に `ProductCode` と `PackageCode` の更新漏れを検出する検証スクリプトを追加しました。

## v0.17.9 (2026-03-17)

### 修正 (Fixed)
- **入力欄の保存候補抑制**: WebView2 の自動入力候補とパスワード自動保存を無効化し、テキストボックス入力時に「保存された情報」ドロップダウンが出にくいように改善しました。
- **履歴リストの選択表示修正**: キーボード移動でスクロールした際、アクティブ行のハイライトが消えることがある問題を修正しました。

## v0.17.8 (2026-03-10)

### 修正 (Fixed)
- **履歴初期化の安定化**: 起動直後やテスト実行時に履歴ファイルが競合し、履歴の読み込みや終了処理が不安定になる問題を修正しました。
- **品質改善**: null 安全性の見直しと、Windows パス・一時ファイル・クリップボード内部更新抑制に関する回帰テストを追加し、更新時の安定性を高めました。

## v0.17.7 (2026-01-03)

### 内部変更 (Internal)
- **コードレビュー反映**: コードレビューのフィードバックに基づき、コード構造のリファクタリング、ログの統一、UIコンポーネントの改善を行いました。
- **メンテナンス**: プロジェクト構成の更新と技術的負債の解消を行いました。

## v0.17.6 (2025-12-31)

### 修正 (Fixed)
- **Blazor Hybrid 初期化**: Fluent UI のイベント（ダブルクリックなど）が正しく発火しない重大な問題を、スクリプト読み込み順序とモジュール設定の修正により解決しました。
- **コード品質**: メンテナンス性と設計ガイドラインへの準拠を向上させるため、内部コード (`MainForm.cs`, `HistoryList.razor`) のリファクタリングを行いました。

## v0.17.5 (2025-12-30)

### 新機能 (Features)
- **QRコード対応**:
    - **QRコード生成**: テキストからQRコード画像を生成する変換機能を追加。
    - **QRコード読み取り**: クリップボード内の画像または画像ファイルから、QRコードを検出してテキストにデコードする機能を追加。

## v0.17.4 (2025-12-30)

### 変更・改善 (Changed/Improved)
- **設定画面のリファクタリング**: 設定項目を「AI設定」「一般設定」「データ・履歴」「アプリ情報」の4つのグループに整理し、視認性と操作性を向上させました。
- **UIホットキー設定の復旧**: 誤って削除されていた「ホットキー2（履歴画面用）」の設定項目を復元し、ラベルを分かりやすく改善しました。

## v0.17.3 (2025-12-30)

### 修正 (Fixed)
- **クイックアクション・ウィジェット**: アイコンが表示されず白い丸だけになる問題、および形状が楕円に変形してしまう問題を修正しました。
    - 描画ロジックを改善し、確実にアイコンが表示されるようにしました。
    - ウィジェットのサイズを 50x50 に固定し、円形が崩れないようにしました。
## [0.17.2] - 2025-12-30
### 新機能
- **クイックアクション・ウィジェット (Quick Action Widget)**: クリップボード更新時にアプリアイコンのフローティング・ウィジェットを表示し、素早く変換画面を開ける機能を追加しました。
    - **背景透明化**: ウィジェットの背景を完全に透過し、アイコンのみが浮いているようなデザインを実現しました。
    - **自動非表示**: 操作がない場合は一定時間で自動的に隠れます。
    - **設定**: 設定画面からウィジェットの有効/無効を切り替え可能です。
- **HTML <-> Markdown 変換**:
    - **Markdown to HTML**: Markdown記法をHTMLに変換する機能を追加。
    - **HTML to Markdown**: HTMLをMarkdownに変換する機能を追加。
    - **Markdown プレビュー改善**: テーブル記法などの検出ロジックを強化し、適切にリッチプレビューが表示されるように改善しました。

## [0.17.1] - 2025-12-30
### パフォーマンスと信頼性の向上
- **UIのレスポンス改善**: 履歴リストの読み込み処理を最適化し、アプリの操作感をよりスムーズにしました。
- **安定性の向上**: 内部的なリソース管理の問題を修正し、長時間使用時の安定性を向上させました。

## [0.17.0] - 2025-12-29
### UXの改善
- **AI分析インジケータ**: AI分析の実行中にスピナーを表示し、進行状況を可視化しました。
- **スマートな推奨表示**: 変換を選択した際、古くなった推奨アクションを自動的に非表示にするようにしました。
- **再分析**: 変換実行後の結果に対しても、自動的に再分析を行うようになりました。
### 設定とオプトイン
- **AI機能のオプトイン化**: AIスマートアクションはデフォルトで無効になりました。設定画面のスイッチから有効化できます。
- **ロジックの分離**: ローカル分析（JSON/URL検出）は、AI設定のON/OFFに関わらず独立して動作するようになりました。

## [0.16.3] - 2025-12-28
### Internal
- **Maintenance**: ビルド警告の解消、不要ファイルの整理、テスト構成の改善を行いました。
- **Release Automation**: リリースプロセスの安定性を向上させるための内部的な修正を行いました。

## [0.16.2] - 2025-12-28
### Fixed
- **設定画面レイアウト修正**: 「アプリケーション情報」セクションでボタンの右端が見切れる問題を修正しました。

## [0.16.1] - 2025-12-28
### Optimization
- **履歴リストの仮想化**: 行の高さを最適化 (30px) し、`ItemKey` を導入することでレンダリングを安定化しました。
- **ツールチップ修正**: プレビュー（ツールチップ）が二重に表示されたり、スクロール中に残ったりする問題を修正しました。

## [0.16.0] - 2025-12-27
### Added
- **AIスマートアクション (AI Smart Actions)**: クリップボードの内容を分析し、最適なアクションを自動提案する機能を追加しました。
    - **JSON整形**: 有効なJSON文字列を検出して整形オプションを提案。
    - **URL処理**: URLを検出して「ブラウザで開く」および「要約を作成」を提案。URLの場合はHTMLプレビューではなく直接ブラウザで開くように最適化されています。
    - **画像保存**: 画像データを検出して「画像ファイルとして保存」を提案。
### Improved
- **推奨アクションのUI改善**: おすすめアクションボタンのレイアウトを調整し、標準メニューと一貫した左寄せスタイルを適用しました（Shadow DOM対応）。

## [0.15.2] - 2025-12-27
### Fixed
- **プレビュー表示の不具合修正**: 画像生成などの変換時に、プレビューが「空」または「インメモリ画像 (プレビュー未対応)」と表示される問題を修正しました。
    - 楽観的UI更新（Optimistic UI Update）を実装し、変換直後に即座にプレビューを表示するようにしました。
    - プレビュー表示用に画像をバックグラウンドで一時ファイルに保存する処理を追加しました。
- **クラッシュ修正**: 画像生成時に発生していた `System.Reflection.TargetInvocationException` (Object is currently in use elsewhere) を修正しました。
    - 画像オブジェクトをUI用とクリップボード書き込み用で分離（クローン）することで、競合状態を解消しました。
- **クリップボード競合回避**: アプリ自身のクリップボード書き込みによる不要な再読み込みを防止し、動作の安定性を向上させました。

## [0.15.1] - 2025-12-26
### Added
- **AI セットアップウィザード**: AI設定を簡単に行えるウィザードを追加しました。ローカルAI (Ollama) やクラウドAI (Gemini, OpenAI, Anthropic) の設定を対話形式でスムーズに行えます。
- **設定ページ**: 「かんたんセットアップ」ボタンを追加し、AIプロバイダーの選択UIを改善しました。
- **インストーラーの改善**: インストール完了画面に「ClipXform を起動する」チェックボックスを追加し、インストール後すぐにアプリを利用開始できるようになりました。
### Changed
- **設定中のウィンドウ挙動**: 設定ページを開いている間、アプリが自動的に隠れないように変更しました。また、常に手前に表示される設定を一時的に無効化し、ブラウザからAPIキーをコピーしやすくしました。
### Fixed
- **Gemini連携**: カスタムAI実行時に発生していた「Preconditions not met」エラーを修正しました。適切なモデルIDが自動設定されるようになり、エラー発生時のメッセージもより具体的になりました。

## [0.15.0] - 2025-12-26
### Added
- **画像生成機能 (Image Generation)**: OpenAI DALL-E 3 モデルを使用して、テキストから高品質な画像を生成できるようになりました。
    - 使用方法: 「画像生成 (AI)」変換を選択し、プロンプトを入力してください。
    - 生成された画像は自動的にクリップボードにコピーされ、履歴にも保存されます。
- **設定画面の強化 (Enhanced Settings)**:
    - **かんたんセットアップウィザード**: 初めての方でも簡単にAIプロバイダーを設定できるウィザードを追加しました。
    - **画像生成専用プロバイダー設定**: テキスト生成とは異なるAIプロバイダーを画像生成用に設定可能になりました。
### Fixed
- **履歴の永続化と重複修正**: メモリ上で生成された画像（AI画像など）が履歴に正しく保存されず、重複して表示されたり再起動後に消えてしまう問題を修正しました。生成された画像はローカルキャッシュに保存され、永続化されます。
- **Ollama ステータスチェック**: 設定画面などで Ollama サーバーの稼働状況を確認できるよう内部ロジックを強化しました。

## [0.14.0] - 2025-12-25
### Pre-release
- **スマート・スニペット (Smart Snippets)**: 定型文の中で動的な値を扱えるようになりました。
    - 対応タグ: `{{DATE}}` (日付), `{{TIME}}` (時刻), `{{CLIPBOARD}}` (クリップボード), `{{INPUT}}` (ユーザー入力)
    - ユーザー入力ダイアログの実装により、スニペット展開時に入力値を反映可能に。
    - 従来の `<date>` マクロも引き続き利用可能。
- **開発者向け**:
    - `SmartSnippetProcessor` の追加と、`IDialogService` を用いたダイアログ実装例の追加。

## [0.13.0] - 2025-12-24
### Added
- **画像ファイルとして保存 (Save as Image)**: クリップボードの画像をファイル（PNG, BMP, JPEG）として直接保存できる機能を追加。
    - 保存したファイルのパスがクリップボードにコピーされます。
    - ファイル自体もクリップボードにセットされるため、エクスプローラー等への直接貼り付けも可能です。
- **スマートプレビューのタブ化**: 複数フォーマット（テキスト、画像、HTML、ファイル）が混在する場合、タブで切り替えて内容を確認できる機能を追加。
- **履歴リストの視認性向上**: 履歴アイテムが保持する全てのデータ形式を複数のアイコンで並べて表示するように改善。
- **変換結果の自動履歴登録**: 変換を実行した際、その結果が即座に履歴リストの先頭に登録されるように改善。

### Changed
- **Navigation Logic Unification**: `HistoryList` と `SnippetList` のキーボードナビゲーションロジックを共通化し、一貫した操作感を提供。
- **UI Logic Separation**: 画像プレビュー生成ロジックを `PreviewService` に抽出。

### Fixed
- **クロススレッド例外の修正**: 画像保存ダイアログ表示時のスレッド操作エラーを修正。
- **GDI+ の例外 (SEHException) 回避**: 画像保存時のリソース管理を強化し、安定性を向上。

## [0.12.0] - 2025-12-23
### Added
- **AI Magic Presets**: Added high-value AI transformation presets to the Action Menu.
    - **Summarize**: Condense clipboard content into key bullet points.
    - **Proofread**: Automatically fix typos and grammatical errors while improving clarity.
    - **Explain Code**: Get detailed explanations for code snippets directly from AI.
- **Custom AI Commands**: Users can now define their own AI transformations with custom prompts, names, and icons.
- **Image Input for AI**: Custom AI commands and presets now support image content (OCR/Analysis) via multimodal AI models.
- **Resizable Transform Panes**: Replaced static layout with a resizable splitter, allowing users to adjust the balance between preview and action menus.
### Fixed
- **Pinning System Logic**: Fixed an issue where dynamically generated custom commands could not be pinned individually. Now uses unique IDs for all transformations.
- **UI Layout Stability**: Improved dialog layout constraints to prevent text areas from overflowing the window boundary.

## [0.11.1] - 2025-12-23
### Added
- **Rich Hotkey Settings UI**: Replaced text fields with a new interactive hotkey input component.
    - **Visual Feedback**: Keys are now displayed as badges (e.g., `Ctrl` + `Shift` + `V`).
    - **Interactive Recording**: Hotkeys can be set by simply pressing the key combination.
    - **Special Triggers**: Easier configuration for "Double Click" triggers via a dropdown menu.

## [0.11.0] - 2025-12-22
### Added
- **Compact Mode**: Added option to hide the sidebar and use a compact navigation menu. Useful for saving desktop space.
- **Window Resizing**: Borderless window can now be resized by dragging the edges. Window size and position are persisted across sessions.
- **Undo Delete**: Added ability to undo the last deletion in History and Snippet lists using `Ctrl + Z`.
- **Keyboard Shortcut Hints**: Added visual hints for common actions (Enter, Ctrl+C, Del) in context menus.
### Changed
- **High-Density Design**: Refined UI padding, font sizes, and row heights to increase information density, inspired by professional text readers.
- **Improved Snippet Management**: Refactored snippet editing into a dedicated dialog component for better maintainability.
- **Optimized Layout**: Enhanced responsiveness of History and Snippet lists to properly fill the window at any size.
### Fixed
- **Context Menu Positioning**: Improved context menu logic to prevent overflowing the screen edge.
- **UI Interaction**: Fixed an issue where the compact menu button could be unresponsive due to drag region overlap.

## [0.10.4] - 2025-12-22
### Added
- **Single Instance Enforcement**: The application now prevents multiple instances from running. Attempting to launch a second instance brings the existing window to the foreground.
- **Enhanced List Interaction**:
    - **History List**: Added double-click support to copy items and minimize the window (equivalent to pressing ENTER). Single click now reliably selects the item.
    - **Snippet List**: Added double-click support to copy snippets and minimize the window.
    - **UI Fix**: Resolved an issue where clicks on the edge of list rows were not registered by switching to row-level click handling.

## [0.10.3] - 2025-12-21
### Fixed
- **Legacy Data Migration**: Fixed an issue where image history items from older versions (pre-0.10.0) were incorrectly identified as text or were not previewable due to changes in data type representation (flags).
    - Added automatic data format re-inference during loading of history and snippets to ensure consistency.
    - Improved robustness of image restoration for items migrated from legacy formats.

## [0.10.2] - 2025-12-21
### Added
- **Robust Error Handling**: Introduced `Result<T>` pattern across all transformation components and AI services.
    - Improved UI feedback when transformations or AI API calls fail.
    - Standardized error reporting for Gemini, OpenAI, Anthropic, and Ollama providers.
- **Improved Update Mechanism**: Renewed `UpdateService` using `AutoUpdater.NET` for more reliable and user-friendly application updates.
### Changed
- **Refactored Navigation**: Replaced the static `BlazorBridge` with a more robust `NavigationService` for managing page transitions and command palette requests.
### Fixed
- **Image Preview & Restoration**:
    - Fixed an issue where image-only history items showed "(No Preview)".
    - Corrected image restoration to the clipboard to avoid file locking and ensure compatibility with applications like Paint.
    - Fixed multi-format detection and rendering in `SmartPreview` and `HistoryList` components.

## [0.10.1] - 2025-12-20
### Fixed
- Fixed a bug where image previews in the History list and their tooltips were not displaying due to a syntax error in the image source URL.
- Fixed an issue where temporary files for images were saved with a generic `.tmp` extension, causing MIME type detection to fail. Now preserves the `.png` extension.
- Added backward compatibility for existing history items with `.tmp` extension to be treated as PNG images.

## [0.10.0] - 2025-12-20
### Added
- **Multiple Clipboard Format Support**: The application now preserves multiple data formats (Text, HTML, Image, FilePaths) simultaneously when capturing from the clipboard.
    - **Full Restoration**: Restoring from history now pushes all saved formats back to the clipboard, ensuring applications like Excel or Word receive the original rich content.
    - **Enhanced Data Model**: Updated `ClipboardData` to store concurrent data types using bitwise flags.
- **Enhanced Debug Logging**: Added detailed logging for clipboard events, format detection, and internal updates to improve troubleshooting.
### Changed
- **Transformation Logic**: Updated all transformation components to support the new multi-format data model.
- **UI Improvements**: Updated the Transform page to prioritize HTML preview when both Text and HTML are available.
### Fixed
- Fixed an issue where HTML content was lost when copying items back to the clipboard from the history list.

## [0.9.2] - 2025-12-19
### Added
- **Auto Update Support**: Implemented automatic update checking on application startup.
    - Checks for new versions via `autoupdate.xml`.
    - Downloads and installs updates seamlessly.

## [0.9.1] - 2025-12-18
### Fixed
- Fixed an issue where copying cells in Excel was recognized as an image instead of text/HTML. Prioritized Text and HTML formats over Image in clipboard processing.

## [0.9.0] - 2025-12-18
### Added
- **Command Palette Implementation**: Added a new, extensible command palette accessible via global hotkey (`Ctrl + Shift + P`).
    - **Unified Search**: Search and execute transformations, navigation commands, and system actions from a single interface.
    - **Context Sensitive**: Only shows transformations that are applicable to the current clipboard content.
    - **System Commands**: Added commands for "Theme Toggle" and "Show Help" directly within the palette.
    - **Navigation**: Added quick navigation commands to move between History, Transform, Snippets, and Settings pages.

## [0.8.0] - 2025-12-17
### Added
- **Local LLM Support**: Added integration with Ollama for local AI processing (configure URL and Model ID in settings).
- **Smart Previews**: Enhanced preview capabilities for text content:
    - **Markdown Rendering**: Automatically renders Markdown as HTML.
    - **JSON Tree View**: Displays JSON in an interactive, collapsible tree structure.
    - **Color Visualization**: Displays color swatches for HEX, RGB, and HSL codes.
    - **UI Toggle**: Added a toggle button to switch between "Rich Preview" and "Raw Text" modes.
### Changed
- **HTML Preview UI**: Unified HTML preview interface with the new Smart Preview toggle system (removed inline source switch).
- **Snippet List View**: Snippet list items now default to "Raw Text" view for compactness, while tooltips retain rich preview capabilities.
- **JSON Parsing**: Improved robustness of JSON detection to support comments and trailing commas.

## [0.7.0] - 2025-12-17
### Added
- **HTML Clipboard Support**: Added support for reading and storing HTML (Rich Text) from the clipboard.
- **HTML Transformations**:
    - **HTML to Markdown**: Converts HTML content to Markdown format.
    - **HTML to Plain Text**: Extracts sanitized plain text from HTML.
    - **Extract Links**: Extracts all hyperlinks from HTML content into a simple list.
    - **Open in Browser**: Opens the HTML content in the system's default browser for preview.
- **History UI Update**: Updated history list to identify and preview HTML content.
- **Transform Page Update**: Updated transformation page to handle HTML content, allowing existing text transformations to work on HTML source code.
- **Smart Preview Update**: Added source code view toggle and sandboxed HTML rendering for HTML content.

## [0.6.6] - 2025-12-16
### Changed
- Updated translation feature to output only the translated text, removing quotes and conversational filler.
- Hardened translation prompt against prompt injection to ensure instructions within the text are treated as data.

## [0.6.5] - 2025-12-14
### Fixed
- Fixed an issue where the active row was not visible (hidden by the header) during keyboard navigation in the History and Snippet lists.
- Improved scrolling behavior to center the active row on screen when navigating with keyboard.

## [0.6.4] - 2025-12-14
### Added
- Added "Auto Start on OS Login" option in settings.
### Fixed
- Fixed visual selection in Transform page when navigating with arrow keys.
- Corrected help text for Enter key in History page to reflect "Copy history" action.
- Fixed a bug where OpenAI and Anthropic API keys were not being saved correctly due to a serialization issue.
- Fixed a bug where changing settings would result in empty API keys for non-Gemini providers.

## [0.6.3] - 2025-12-13
### Changed
- Improved keyboard navigation in History and Snippet lists: pressing `Up` at the top or `Down` at the bottom of the list now loops focus back to the search box.

## [0.6.2] - 2025-12-13
### Fixed
- Fixed an issue where the main window would immediately close after being triggered by a hotkey due to premature deactivation.

## [0.6.1] - 2025-12-11
### Fixed
- Improved clipboard stability by adding retry mechanism for SetText, SetFilePaths, SetImage, and SetImageFromFile operations.
- Corrected arrow key navigation in history list when search box is active.
### Added
- Enter key in history list now copies the selected item to clipboard and minimizes the window, regardless of AutoPaste setting (if AutoPaste is off, it no longer navigates to transform page).
- Added Start Menu shortcut to installer configuration (located in a dedicated 'ClipXform' folder).
- Enabled `RemovePreviousVersions` in installer to ensure clean upgrades.

## [0.5.0] - 2025-12-07
### Added
- Snippet management page with add, edit, delete, copy, and transform functionalities.
- Snippet service with persistence to JSON file.
- `ISnippetService` and `SnippetService` for managing text snippets.
- `SnippetItem` model for representing snippets.
- Tray icon context menu item to show snippets page.
### Changed
- Refactored `IClipboardService` to separate clipboard monitoring concerns into `IClipboardMonitor`.
- Refactored `ClipboardService` to implement `IClipboardService` and use `IClipboardMonitor`.
- `MainForm` now uses `IClipboardMonitor` for clipboard change events.
- `ITransformationService` and `TransformationService` now handle dynamic loading of transformations.
- `TransformPage.razor` updated to use `ITransformationService`.
- `ContextMenuService` now dynamically builds context menu items based on available transformations.
- Updated Fluent UI to 4.8.1.
- Project icon updated to `appicon.ico`.
### Fixed
- Fixed an issue where the app would paste immediately after showing the Transform page, even if AutoPaste was disabled, due to a race condition with hotkey activation.
- Fixed an issue where `MainForm` would not always activate on `ShowWindow` call.

## [0.1.0-alpha] - 2025-06-20
### Added
- Initial setup of ClipXform with basic clipboard monitoring and transformation capabilities.
- History tracking for copied items.
- Basic transformations: Base64 Encode/Decode, JSON Format.
- UI built with Blazor Hybrid and Fluent UI.
- System Tray integration.
- Hotkey support to show/hide main window and directly open transform/history pages.
- AI integration with Gemini (via `GeminiClient`).
- Settings page.
