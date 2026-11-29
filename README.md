**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab 식구 갤러리

연구실 식구(박사·조수 하루·초파리 연구원·주판봇·인턴 시아·인턴 모아·X1~X3)와 MONEY-ROBO가 등장한 그림을 `github.com/adminmrobo`의 모든 공개 저장소에서 모아 보여 주는 갤러리입니다.

- 사이트: https://adminmrobo.github.io/ahnboat_lab_gallery/
- 그림마다 **원본 이미지**, **만든 프롬프트**(네거티브 포함), **실린 콘텐츠 이름**, **저장소 주소**, **생성일**, 같은 그림이 쓰인 다른 저장소를 보여 줍니다.
- **캐릭터 내비게이터**: 캐릭터를 눌러 거르고, 여러 명을 누르면 함께 나오는 그림을 찾습니다.
- **검색**: 캐릭터 이름(한국어·영어), 표정 이름(예: `하루 기쁨`), 콘텐츠 이름, 저장소, 파일 이름, 프롬프트 본문까지 찾습니다.
- 거르기: 종류(표지·장면·표정·포즈·모션·설정 시트·기타), 콘텐츠, 생성 월, 프롬프트 있는 것만. 주소(#)에 조건이 남아 그대로 공유할 수 있습니다.

> **MONEY-ROBO는 (주)M-Robo의 상표권이 있는 캐릭터로, 비상업적·상업적 이용이 모두 제한됩니다.**

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 데이터를 만드는 방법

| 항목 | 어디서 가져오나 |
|---|---|
| 그림 | 각 저장소의 png·jpg·webp·gif (같은 파일은 git 해시로 하나로 묶음) |
| 생성일 | 그 그림 파일이 저장소에 처음 올라간 커밋 날짜 |
| 프롬프트 | `specs/**.json`의 `prompt_en`·`negative_en`, `docs/` 그림 요청서(md)의 코드 블록·표 |
| 콘텐츠 이름 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 제목 순 |
| 캐릭터 | 파일 경로·명세의 `characters`/`who`·프롬프트의 캐릭터 묘사·요청서의 ‘등장:’ 줄 |

- 그림은 복사하지 않고 원래 저장소의 원본 주소를 가리킵니다. 목록 썸네일만 이미지 축소 서비스(wsrv.nl)로 줄여 보여 주고, 실패하면 원본을 씁니다.
- 시트에서 잘라 낸 컷(모션 프레임·헤어·작업복 등)은 시트를 만든 프롬프트를 보여 줍니다.
- 요청서에 영어 프롬프트 없이 장면 요지만 적힌 경우 ‘그림 지시문 (요약)’으로 표시합니다.
- 회사 저장소 `newsreporter_*`와 비공개 저장소는 넣지 않습니다.

## 갱신

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**자동 갱신**: `.github/workflows/build.yml`이 15분마다 표지 현황(ahnboat_lab_cover_status)의 최신 커밋을 확인하고, 지난번에 만든 뒤로 바뀌었으면 갤러리를 다시 만들어 커밋합니다. 표지 현황 수집이 끝날 때 바로 부르는 신호도 받습니다.
표지 현황에 새로 잡힌 저장소는 `scripts/sync_repos.py`가 `scripts/repos.txt`에 자동으로 더합니다. 넣지 않을 저장소는 `scripts/repos_skip.txt`에 적습니다.

글 · 안상선 ((주)M-Robo 대표)

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="en"></a>

# Ahn-boat Lab Cast Gallery

A gallery of images featuring the lab's cast (Doctor, assistant Haru, Fruit Fly Researcher, AbaBot, intern Sia, intern Moa, X1–X3) and MONEY-ROBO, collected from all public repositories under `github.com/adminmrobo`.

- Site: https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html
- Each image shows the **original image**, the **prompt used to make it** (including negative prompt), the **content title it appeared in**, the **repository link**, the **creation date**, and other repositories where the same image is used.
- **Character navigator**: click characters to filter; select several to find images they appear in together.
- **Search**: finds character names (Korean and English), expression names (e.g. `Haru joy`), content titles, repositories, file names, and full prompt text.
- Filters: type (cover, scene, expression, pose, motion, settings sheet, other), content, creation month, and only-with-prompts. Filters are kept in the URL (#) so you can share the exact view.

> **MONEY-ROBO is a character with trademark rights held by M-Robo Inc.; both non-commercial and commercial use are restricted.**

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on the first visit to the Korean page, if the browser language is supported, you are moved to that language's edition. Opening a translated address goes straight there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## How the data is built

| Item | Source |
|---|---|
| Figure | png, jpg, webp, and gif from each repository (identical files are merged by git hash) |
| Creation date | The commit date when the image file was first added to the repository |
| Prompt | `prompt_en` and `negative_en` in `specs/**.json`; code blocks and tables in the request docs (md) under `docs/` |
| Content title | In order: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README titles |
| Character | `characters`/`who` in file paths and specs; character descriptions in prompts; ‘Cast:’ lines in request docs |

- Images are not copied; they link to the originals in their source repositories. Only list thumbnails are shrunk through an image resizing service (wsrv.nl); if that fails, the original is used.
- Crops from sheets (motion frames, hair, work clothes, etc.) show the prompt that generated the sheet.
- Where a request doc has no English prompt and only a scene summary, it is labeled ‘Image instruction (summary)’.
- Company repositories (`newsreporter_*`) and private repositories are not included.

## Updates

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Automatic updates**: `.github/workflows/build.yml` checks the latest commit of the cover status repository (ahnboat_lab_cover_status) every 15 minutes, and if it has changed since the last build, rebuilds the gallery and commits it. It also responds immediately when the cover status collection finishes.
New repositories detected in the cover status are automatically added to `scripts/repos.txt` by `scripts/sync_repos.py`. Repositories to exclude are listed in `scripts/repos_skip.txt`.

Text · Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# Ahn-boat Lab 角色图库

这是一个汇集研究室成员（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）以及 MONEY-ROBO 登场图片的图库，图片取自 `github.com/adminmrobo` 的所有公开仓库。

- 网站：https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html
- 每张图片都会显示 **原图**、**所用提示词**（包括负面提示词）、**刊载内容名称**、**仓库地址**、**生成日期**，以及使用同一图片的其他仓库。
- **角色导航**：点击角色进行筛选，选择多个角色可查找同时出现的图片。
- **搜索**：可搜索角色名（中文·英文）、表情名（例如 `Haru 高兴`）、内容名称、仓库、文件名，甚至提示词正文。
- 筛选：类型（封面·场景·表情·姿势·动作·设定图·其他）、内容、生成月份、仅限有提示词的。筛选条件会保留在地址（#）中，可直接分享。

> **MONEY-ROBO 是 (株)M-Robo 拥有商标权的角色，非商业与商业用途均受限制。**

## 语言

本系列可以韩语原版及 6 种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## 数据的生成方法

| 项目 | 数据来源 |
|---|---|
| 图 | 各仓库中的 png·jpg·webp·gif（相同文件通过 git 哈希合并为一个） |
| 生成日期 | 该图片文件首次提交到仓库的 commit 日期 |
| 提示词 | `specs/**.json` 中的 `prompt_en`·`negative_en`，以及 `docs/` 图片请求书（md）中的代码块和表格 |
| 内容名称 | 依次取自 `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README 标题 |
| 角色 | 文件路径和规格中的 `characters`/`who`，提示词中的角色描述，以及请求书中“出场：”一行 |

- 图片不会被复制，而是链接到原仓库的原图地址。列表缩略图通过图像缩放服务（wsrv.nl）缩小显示，若失败则使用原图。
- 从原图表中裁剪出的画面（动作帧·发型·工作服等）会显示制作该原图表的提示词。
- 若请求书中没有英文提示词、只写了场景摘要，则显示为“图像指令（摘要）”。
- 不包括公司仓库 `newsreporter_*` 及非公开仓库。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自动更新**：`.github/workflows/build.yml` 每 15 分钟检查一次封面现状（ahnboat_lab_cover_status）的最新提交，若自上次生成后有变化，则重新生成图库并提交。封面现状收集完成时也会立即触发更新。
封面现状中新发现的仓库会由 `scripts/sync_repos.py` 自动添加到 `scripts/repos.txt`。不需要收录的仓库请写入 `scripts/repos_skip.txt`。

撰文 安尚善（(株)M-Robo CEO）

---

<a id="ja"></a>

# Ahn-boat Lab 家族ギャラリー

研究室のメンバー（博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）と MONEY-ROBO が登場する絵を、`github.com/adminmrobo` のすべての公開リポジトリから集めて見せるギャラリーです。

- サイト：https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html
- 絵ごとに **原画像**、**使われたプロンプト**（ネガティブを含む）、**掲載されたコンテンツ名**、**リポジトリのアドレス**、**作成日**、同じ絵が使われている他のリポジトリを表示します。
- **キャラクターナビゲーター**：キャラクターを押して絞り込み、複数人を押すと一緒に登場する絵を探せます。
- **検索**：キャラクター名（日本語・英語）、表情名（例：`ハル 喜び`）、コンテンツ名、リポジトリ、ファイル名、プロンプト本文まで探せます。
- 絞り込み：種類（表紙・場面・表情・ポーズ・モーション・設定シート・その他）、コンテンツ、作成月、プロンプトありのみ。アドレス（#）に条件が残るので、そのまま共有できます。

> **MONEY-ROBOは株式会社M-Roboの商標権があるキャラクターで、非商用・商用のどちらの利用も制限されています。**

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## データの作り方

| 項目 | どこから取得するか |
|---|---|
| 図 | 各リポジトリの png・jpg・webp・gif（同じファイルは git ハッシュで一つにまとめる） |
| 作成日 | その絵のファイルがリポジトリに初めてコミットされた日付 |
| プロンプト | `specs/**.json` の `prompt_en`・`negative_en`、`docs/` の絵のリクエスト書（md）のコードブロック・表 |
| コンテンツ名 | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README タイトルの順 |
| キャラクター | ファイルパス・仕様の `characters`/`who`・プロンプトのキャラクター描写・リクエスト書の「登場：」行 |

- 絵はコピーせず、元のリポジトリの原画アドレスを参照します。一覧のサムネイルだけ画像縮小サービス（wsrv.nl）で縮小して表示し、失敗した場合は原画を使います。
- シートから切り出したカット（モーションのフレーム・ヘア・作業服など）は、シートを作ったプロンプトを表示します。
- リクエスト書に英語のプロンプトがなく場面の要旨だけ書かれている場合は、「画像指示文（要約）」として表示します。
- 会社リポジトリ `newsreporter_*` と非公開リポジトリは含めません。

## 更新

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**自動更新**：`.github/workflows/build.yml` が15分ごとに表紙の進捗（ahnboat_lab_cover_status）の最新コミットを確認し、前回作成後に変わっていればギャラリーを作り直してコミットします。表紙進捗の収集が終わったときにすぐ呼び出す信号も受け取ります。
表紙の進捗に新しく見つかったリポジトリは、`scripts/sync_repos.py` が `scripts/repos.txt` に自動で追加します。含めないリポジトリは `scripts/repos_skip.txt` に記入します。

文 · アン・サンソン（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Ahn-boat Lab oila galereyasi

Laboratoriya oilasi a'zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia, stajyor Moa, X1–X3) va MONEY-ROBO koʻringan rasmlarni `github.com/adminmrobo`dagi barcha ochiq repozitoriylardan yigʻib koʻrsatadigan galereya.

- Sayt: https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html
- Har bir rasm uchun **asl rasm**, **yaratilgan prompt** (negativ bilan birga), **joylashgan kontent nomi**, **repozitoriy manzili**, **yaratilgan sana** va xuddi shu rasm ishlatilgan boshqa repozitoriylar koʻrsatiladi.
- **Personaj navigatori**: personajni bosib filtrlang; bir nechtasini bossangiz, birga chiqqan rasmlarni topasiz.
- **Qidiruv**: personaj nomi (oʻzbekcha, ingliz tilida), ifoda nomi (masalan `Haru quvnoq`), kontent nomi, repozitoriy, fayl nomi va prompt matnigacha qidiradi.
- Filtr: turi (muqova, sahna, ifoda, poza, harakat, sozlama varaqlari, boshqa), kontent, yaratilgan oy, faqat prompti borlari. Manzil (#) ichida shartlar qoladi, shuning uchun uni aynan shu holda ulashish mumkin.

> **MONEY-ROBO — (ʻM-Robo) kompaniyasining savdo belgisi bilan himoyalangan personaj; noтijorat va tijorat maqsadida foydalanish ikkalasi ham cheklangan.**

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Maʼlumot qanday yaratiladi

| Maʼlumot | Qayerdan olinadi |
|---|---|
| Rasm | Har bir repozitoriydagi png·jpg·webp·gif (bir xil fayl git xeshi boʻyicha bitta qilib birlashtiriladi) |
| Yaratilgan sana | Rasm fayli repozitoriyga birinchi marta yuklangan commit sanasi |
| Prompt | `specs/**.json` ichidagi `prompt_en`·`negative_en`, `docs/` rasm soʻrovlari (md) ichidagi kod bloklari va jadvallar |
| Kontent nomi | `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → README sarlavhasi tartibida |
| Personaj | Fayl yoʻli va spetsifikatsiyadagi `characters`/`who`, promptdagi personaj tavsifi, soʻrovdagi «Ishtirokchilar:» qatori |

- Rasm nusxalanmaydi, balki asl repozitoriydagi manzilga bogʻlanadi. Roʻyxatdagi kichik rasmlar rasm kichraytirish xizmati (wsrv.nl) orqali koʻrsatiladi; xato boʻlsa, asl rasm olinadi.
- Varaqdan kesib olingan kadrlar (harakat kadrlari, soch, ish kiyimi va h.k.) uni yaratgan prompt bilan koʻrsatiladi.
- Soʻrovda ingliz tilidagi prompt boʻlmasdan, faqat sahna mazmuni yozilgan boʻlsa, «Rasm koʻrsatmasi (qisqacha)» deb belgilanadi.
- Kompaniya repozitoriylari `newsreporter_*` va yopiq repozitoriylar kiritilmaydi.

## Yangilash

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Avtomatik yangilash**: `.github/workflows/build.yml` har 15 daqiqada muqova holati (ahnboat_lab_cover_status) ning oxirgi commitini tekshiradi; oldingi yaratishdan keyin oʻzgargan boʻlsa, galereyani qayta yaratib commit qiladi. Muqova holatini yigʻish tugaganda darhol ishga tushadigan signalni ham qabul qiladi.
Muqova holatiga yangi tushgan repozitoriylar `scripts/sync_repos.py` tomonidan `scripts/repos.txt` ga avtomatik qoʻshiladi. Kiritilmasligi kerak boʻlgan repozitoriylar `scripts/repos_skip.txt` ga yoziladi.

Matn — Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Галерея семьи Ahn-boat Lab

Галерея собирает рисунки с членами лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, Стажёрка Сия, Стажёрка Моа, X1–X3) и MONEY-ROBO из всех публичных репозиториев `github.com/adminmrobo`.

- Сайт: https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html
- Для каждого рисунка показаны **оригинал**, **созданный промпт** (включая негативный), **название контента**, **адрес репозитория**, **дата создания** и другие репозитории, где использован тот же рисунок.
- **Навигатор по персонажам**: нажмите на персонажа, чтобы отфильтровать, или выберите нескольких, чтобы найти рисунки с ними вместе.
- **Поиск**: ищет по имени персонажа (на русском и английском), названию выражения (например, `Хару радость`), названию контента, репозиторию, имени файла и тексту промпта.
- Фильтры: тип (обложка, сцена, выражение, поза, анимация, лист настроек, прочее), контент, месяц создания, только с промптом. Условия сохраняются в адресе (#), поэтому ссылкой можно поделиться.

> **MONEY-ROBO — персонаж с торговой маркой (ООО «M-Robo»), и его использование как в некоммерческих, так и в коммерческих целях запрещено.**

## Язык

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐, либо нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Как создаются данные

| Пункт | Откуда берётся |
|---|---|
| Рисунок | png, jpg, webp, gif из каждого репозитория (одинаковые файлы объединяются по хешу git) |
| Дата создания | Дата коммита, в котором файл рисунка впервые появился в репозитории |
| Промпт | `prompt_en` и `negative_en` из `specs/**.json`, блоки кода и таблицы из запросов к рисункам (md) в `docs/` |
| Название контента | По порядку: `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → заголовок README |
| Персонажи | Путь к файлу и `characters`/`who` из спецификаций, описание персонажа в промпте, строка «Изображены:» в запросе к рисунку |

- Рисунки не копируются: ссылки ведут на оригиналы в исходных репозиториях. Для миниатюр в списке используется сервис уменьшения изображений (wsrv.nl), а при сбое показывается оригинал.
- Кадры, вырезанные из листа (кадры анимации, причёски, рабочая одежда и т. п.), показывают промпт, которым был создан лист.
- Если в запросе есть только описание сцены без английского промпта, оно отмечено как «Указание для рисунка (кратко)».
- Корпоративные репозитории `newsreporter_*` и закрытые репозитории не включаются.

## Обновление

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Автообновление**: `.github/workflows/build.yml` каждые 15 минут проверяет последний коммит в статусе обложек (ahnboat_lab_cover_status) и, если он изменился с прошлой сборки, пересобирает галерею и делает коммит. Также принимается сигнал, который отправляется сразу после завершения сбора статуса обложек.
Новые репозитории, появившиеся в статусе обложек, автоматически добавляются в `scripts/repos.txt` скриптом `scripts/sync_repos.py`. Репозитории, которые нужно исключить, перечисляются в `scripts/repos_skip.txt`.

Текст — Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng trưng bày gia đình Ahn-boat Lab

Đây là phòng trưng bày gom các hình vẽ có sự xuất hiện của thành viên phòng thí nghiệm (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia, thực tập sinh Moa, X1~X3) và MONEY-ROBO, lấy từ mọi kho công khai của `github.com/adminmrobo`.

- Trang web: https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html
- Với mỗi hình, phòng trưng bày hiển thị **ảnh gốc**, **prompt đã tạo ra** (kèm prompt phủ định), **tên nội dung đã đăng**, **địa chỉ kho lưu trữ**, **ngày tạo**, và các kho khác có dùng cùng hình.
- **Bộ điều hướng nhân vật**: nhấn vào một nhân vật để lọc, nhấn nhiều người để tìm tranh có họ cùng xuất hiện.
- **Tìm kiếm**: tìm theo tên nhân vật (tiếng Hàn và tiếng Anh), tên biểu cảm (ví dụ `Haru vui`), tên nội dung, kho lưu trữ, tên tệp và cả nội dung prompt.
- Bộ lọc: loại (bìa, cảnh, biểu cảm, tư thế, chuyển động, tấm thiết lập, khác), nội dung, tháng tạo, chỉ có prompt. Các điều kiện được giữ lại trong địa chỉ (#) nên có thể chia sẻ nguyên trạng.

> **MONEY-ROBO là nhân vật thuộc quyền nhãn hiệu của M-Robo Co., Ltd., và mọi hình thức sử dụng, cả phi thương mại lẫn thương mại, đều bị hạn chế.**

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu phía trên, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/ahnboat_lab_gallery/index.vi.html) |
<!-- /i18n:langtable -->

## Cách tạo dữ liệu

| Mục | Lấy từ đâu |
|---|---|
| Hình | png, jpg, webp, gif trong từng kho (các tệp giống nhau được gộp thành một theo mã băm git) |
| Ngày tạo | Ngày commit đầu tiên đưa tệp hình đó lên kho |
| Prompt | `prompt_en` và `negative_en` trong `specs/**.json`; khối mã và bảng trong tệp yêu cầu hình (md) của `docs/` |
| Tên nội dung | Theo thứ tự `ahnboat_lab_cover_status/data/catalog.json` → `cover_manifest.json` → tiêu đề README |
| Nhân vật | Đường dẫn tệp và `characters`/`who` trong đặc tả; mô tả nhân vật trong prompt; dòng “Xuất hiện:” trong tệp yêu cầu |

- Hình không được sao chép; phòng trưng bày trỏ tới địa chỉ gốc trong kho nguồn. Chỉ ảnh thu nhỏ trong danh sách được thu nhỏ qua dịch vụ wsrv.nl; nếu lỗi thì dùng ảnh gốc.
- Các khung cắt từ tấm bảng (khung chuyển động, tóc, trang phục làm việc…) hiển thị prompt đã tạo ra tấm bảng đó.
- Nếu yêu cầu không có prompt tiếng Anh mà chỉ có tóm tắt cảnh, thì hiển thị là “Chỉ dẫn vẽ (tóm tắt)”.
- Không đưa vào các kho công ty `newsreporter_*` và các kho riêng tư.

## Cập nhật

```sh
sh scripts/collect.sh          # repos.txt의 저장소를 받아 data/gallery.json, data/prompts.json 다시 만들기
```

**Tự động cập nhật**: `.github/workflows/build.yml` kiểm tra commit mới nhất của trạng thái bìa (ahnboat_lab_cover_status) mỗi 15 phút, và nếu có thay đổi kể từ lần tạo trước thì tạo lại phòng trưng bày và commit. Khi việc thu thập trạng thái bìa kết thúc, một tín hiệu cũng được gửi để chạy ngay.
Kho mới xuất hiện trong trạng thái bìa sẽ được `scripts/sync_repos.py` tự động thêm vào `scripts/repos.txt`. Kho nào không muốn đưa vào thì ghi trong `scripts/repos_skip.txt`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)
