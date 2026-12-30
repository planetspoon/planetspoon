# Planetspoon

생활 계산기, Notezi, 간편메모(SimpleNote), 달빛 마작, 두칸정원, 물꽃 퍼즐의 개인정보처리방침을 제공하는 정적 웹사이트입니다. HTML과 공통 CSS만 사용하므로 패키지 설치나 빌드가 필요하지 않습니다. JavaScript를 사용하지 않으며, 각 정책은 독립된 HTML 페이지로 직접 열 수 있습니다.

## 페이지

현재 원격 저장소 `planetspoon/planetspoon`의 기본 GitHub Pages 주소를 기준으로 한 **배포 후 URL**입니다.

| 페이지 | URL | 파일 |
| --- | --- | --- |
| 홈페이지 | https://planetspoon.github.io/planetspoon/ | `docs/index.html` |
| 생활 계산기 | https://planetspoon.github.io/planetspoon/calcmate/privacy/ | `docs/calcmate/privacy/index.html` |
| Notezi | https://planetspoon.github.io/planetspoon/notezi/privacy/ | `docs/notezi/privacy/index.html` |
| 간편메모(SimpleNote) | https://planetspoon.github.io/planetspoon/simplenote/privacy/ | `docs/simplenote/privacy/index.html` |
| 달빛 마작 · 한국어 | https://planetspoon.github.io/planetspoon/mahjong/privacy/ | `docs/mahjong/privacy/index.html` |
| 달빛 마작 · 영어 | https://planetspoon.github.io/planetspoon/mahjong/privacy/en/ | `docs/mahjong/privacy/en/index.html` |
| 두칸정원 · 한국어 | https://planetspoon.github.io/planetspoon/twocellgarden/privacy/ | `docs/twocellgarden/privacy/index.html` |
| 두칸정원 · 영어 | https://planetspoon.github.io/planetspoon/twocellgarden/privacy/en/ | `docs/twocellgarden/privacy/en/index.html` |
| 물꽃 퍼즐 · 한국어 | https://planetspoon.github.io/planetspoon/waterbloom/privacy/ | `docs/waterbloom/privacy/index.html` |
| 물꽃 퍼즐 · 영어 | https://planetspoon.github.io/planetspoon/waterbloom/privacy/en/ | `docs/waterbloom/privacy/en/index.html` |

운영자명은 Planetspoon, 문의 이메일은 `planetspoon.support@gmail.com`입니다. 스타일과 아이콘은 `docs/assets/`에서 관리합니다. 모든 내부 경로는 상대 경로이므로 사용자 사이트나 프로젝트 사이트에서 별도의 경로 설정 없이 동작합니다.

생활 계산기의 표시 이름과 소개 문구는 `calcmate-app/app.json`, `calcmate-app/store-assets/listing/ko.json`을 기준으로 2026년 10월 29일 반영했습니다. 프로젝트 식별자와 정책 URL의 경로는 `calcmate`입니다.

Planetspoon 파비콘은 선택된 C안 ‘Quiet orbit’을 SVG로 제작한 `docs/assets/favicon.svg`를 사용합니다. 짙은 녹색 바탕에 연두색 행성과 궤도를 배치했으며, 모든 페이지의 브라우저 아이콘과 헤더 심볼에서 같은 파일을 사용합니다.

## 로컬 확인

저장소 루트에서 실행합니다.

```sh
python3 -m http.server 4173 --bind 127.0.0.1 --directory docs
```

브라우저에서 http://127.0.0.1:4173/ 에 접속합니다. 종료할 때는 터미널에서 `Ctrl+C`를 누릅니다.

## GitHub Actions로 배포

1. [저장소의 Pages 설정](https://github.com/planetspoon/planetspoon/settings/pages)을 엽니다.
2. **Build and deployment → Source → GitHub Actions**를 선택합니다. GitHub Free를 사용하는 경우 저장소가 공개 상태여야 합니다.
3. 변경 사항을 직접 커밋하고 `release` 브랜치에 push합니다. **Settings → Environments → github-pages**에 배포 브랜치 제한이 있으면 `release`를 허용합니다.
4. [Actions](https://github.com/planetspoon/planetspoon/actions)에서 **Deploy GitHub Pages**가 성공했는지 확인합니다. 수동 실행 시 **Run workflow**에서 `release` 브랜치를 선택합니다.
5. 배포 작업에 표시된 HTTPS 주소에서 홈페이지와 각 정책 페이지를 확인합니다. 달빛 마작은 한국어와 영어 사이의 전환도 확인합니다.

`.github/workflows/pages.yml`은 GitHub의 공식 정적 사이트 템플릿을 따릅니다. `release`에 push하면 `docs/`만 Pages 아티팩트로 업로드하고 배포합니다. 수동 실행을 포함해 `release` 브랜치에서만 배포 작업을 실행합니다. 저장소 문서와 개발 설정은 배포 대상에 포함하지 않습니다.

Actions를 사용하지 않으려면 워크플로 파일을 삭제하고 Pages의 Source를 **Deploy from a branch**, 브랜치를 **release**, 폴더를 **/docs**로 설정합니다. 두 배포 방식을 동시에 운영할 필요는 없습니다.

계정 루트 주소인 `https://planetspoon.github.io/`를 사용하려면 저장소 이름이 `planetspoon.github.io`여야 합니다. 현재 저장소 이름은 `planetspoon`이므로 기본 주소에 `/planetspoon/`이 포함됩니다. 사용자 지정 도메인을 연결한 경우에는 실제 배포 주소를 사용하세요.

## 앱스토어 연결

배포 성공을 확인한 후 각 앱의 App Store Connect **App Privacy → Privacy Policy URL**에 해당 앱의 정책 URL을 입력합니다. Google Play Console의 개인정보처리방침에도 같은 URL을 사용할 수 있습니다.

앱 안에서도 해당 URL을 열 수 있어야 합니다. 이 저장소는 웹사이트만 관리하며 앱 저장소는 수정하지 않았습니다. 조사 시점에 생활 계산기의 앱 정보 화면에는 정책 설명만 있고 링크 열기 동작이 없었으며, Notezi 설정에도 정책 링크가 없었습니다. 두 앱의 설정 화면에 위 URL을 연결하는 작업이 별도로 필요합니다.

간편메모도 2026년 12월 14일 확인한 `src/features/setting/screens/SettingScreen.tsx`에는 개인정보처리방침 링크가 없습니다. 웹 배포 후 간편메모의 설정과 스토어 등록 정보에 위 `simplenote/privacy/` 주소를 연결해야 합니다.

달빛 마작의 Google Play 등록명은 **Moonlit Mahjong**, App Store 등록명은 **Moonlit Mahjong Solitaire**입니다. 두 앱의 식별자는 `com.planetspoon.mahjong`입니다. 배포 후 영어 기본 등록 정보에는 `mahjong/privacy/en/`, 한국어 등록 정보에는 `mahjong/privacy/`를 사용합니다. 게임의 ‘광고 개인정보 설정’은 Google이 요청할 때만 표시되는 동의 관리 메뉴입니다. 앱 설정에서 언제든지 정책을 열 수 있는 링크는 별도로 연결해야 합니다.

## 정책의 근거와 유지보수

정책은 2026년 10월 28일 로컬의 `calcmate-app`과 `notezi-app` 구현, 설치 의존성, iOS 개인정보 선언을 확인해 작성했습니다. 두 앱의 스토어 등록용 아이콘을 재사용했습니다. Notezi 정책은 2026년 11월 16일 `notezi-app`의 `11845c5` 커밋(앱 1.00.00, 빌드 1)을 기준으로 다시 확인했습니다. 체크리스트 진행률의 기기 내 계산, 시작 도구, 다시 사용한 목록의 별도 보관·삭제, 공유 수신 대기 파일과 알림 제목의 본문 대체 표시를 반영했으며, 홈페이지 소개와 Notezi 아이콘도 현재 앱에 맞췄습니다. Notezi는 아직 정식 출시 전이므로 정책의 공개일과 앱 적용일을 구분하고, 앱 적용일은 정식 출시일로 안내합니다. 이전 출시나 개정을 전제로 하는 시행 이력은 표시하지 않습니다.

| 정책 항목 | 확인한 구현 |
| --- | --- |
| 생활 계산기 저장 항목 | `src/data/migrations/001_initial_schema.ts`, `src/features/settings/store/settingsStore.ts` |
| 생활 계산기 백업·공유 | `src/features/backup/screens/BackupScreen.tsx`, `src/shared/files/textFiles.ts`, `src/features/results/components/ResultActions.tsx` |
| 생활 계산기 기록 보관 기간 | `src/features/settings/components/RecordRetentionCleanup.tsx`, `src/data/repositories/sqlite/RecordsRepository.ts` |
| Notezi 저장 항목 | `src/db/schema.ts`, `src/features/notes/screens/NoteEditorScreen.tsx` |
| Notezi 진행률·시작 도구·다시 사용 | `src/db/queries/workspace.ts`, `src/features/workspace/starters.ts`, `src/features/workspace/checklists.ts` |
| Notezi 공유 수신 임시 파일 | `src/features/sharing/incomingShares.ts`, `ios/NoteziShare/ShareViewController.m` |
| Notezi 알림 제목 | `src/utils/text.ts`, `src/features/reminders/notifications.ts` |
| Notezi 백업·복원 사본 | `src/features/backup/backup.ts` |
| Notezi 내보내기·알림·삭제 | `src/features/notes/export.ts`, `src/features/reminders/notifications.ts`, `src/db/queries/notes.ts` |
| 수집·추적 선언 | 각 앱의 `ios/<앱 이름>/PrivacyInfo.xcprivacy`, `package.json` |

공개 전에는 실제 출시 빌드의 SDK·권한·데이터 처리 방식이 본문과 일치하는지 확인합니다. 특히 Notezi의 다시 사용한 목록, 휴지통, 복원 전 안전 백업, 캐시와 외부 사본은 서로 다른 삭제 대상을 뜻합니다. 문의 이메일을 처리 목적 달성 후 삭제한다는 운영 방침도 실제 문의 관리에 적용해야 합니다.

정보 수집·동기화·광고·분석 기능을 추가하거나 문의 처리 방식이 바뀌면 해당 앱의 HTML 본문과 시행일·최종 수정일을 함께 갱신합니다. 필요한 경우 홈페이지의 요약도 수정합니다.

## 간편메모 정책의 근거

2026년 12월 14일 로컬 `SimpleNote`의 `0bbe478` 커밋(앱 1.6.3, 빌드 16)을 기준으로 작성했습니다. 한국어 표시 이름 ‘간편메모’는 `store-assets/listing/ko.md`를 따르며, 정책 경로는 `simplenote`입니다. 아이콘은 `store-assets/google/app-icon-512.png`를 `docs/assets/simplenote.png`로 복사했습니다.

| 정책 항목 | 확인한 구현 |
| --- | --- |
| 메모·사진·설정의 기기 내 저장 | `src/database/models/`, `src/database/index.ts`, `src/redux/store.ts` |
| 사진 선택·카메라 첨부 | `src/features/edit/screens/EditScreen.tsx`, `ios/Notepad/Info.plist` |
| 앱 잠금 값 저장·해제 | `src/features/lock/store/LockSlice.ts`, `src/features/lock/screens/LockSettingScreen.tsx`, `src/redux/store.ts` |
| JSON 백업 항목·50MB 제한 | `src/features/transfer/backup.ts` |
| 복원 시 기존 메모에 새 사본 추가 | `src/features/transfer/backupRepository.ts`, `src/features/transfer/transferActions.ts` |
| 파일 선택·저장·임시 사본 정리 | `src/features/transfer/fileAccess.ts` |
| 텍스트만 공유·TXT 내보내기 | `src/features/edit/components/NoteActionsMenu.tsx`, `src/features/transfer/backup.ts` |
| 메모·첨부 사진 삭제 | `src/features/edit/store/saveEdit.ts`의 `deleteEdit`, `saveEdit` |
| 수집·추적 선언과 의존성 | `ios/Notepad/PrivacyInfo.xcprivacy`, `package.json`, `android/app/src/main/AndroidManifest.xml` |

백업은 메모와 사진을 담는 암호화되지 않은 JSON이며, 잠금 PIN·비밀번호와 설정은 포함하지 않습니다. 복원은 기존 메모를 교체하지 않고 새 메모를 추가합니다. 앱에는 휴지통이 없고, 앱 잠금은 데이터베이스나 잠금 값을 암호화하지 않습니다. 임시 파일 정리는 시도하지만 강제 종료나 삭제 실패까지 보장하지 않으며, 외부 저장·공유 사본은 별도로 삭제해야 합니다. 본문에는 이러한 실제 동작을 구분해 안내했습니다.

## 달빛 마작 정책의 근거

2026년 12월 30일 로컬 `mahjong`의 Android·iOS 출시용 빌드와 소스를 확인했습니다. 게임은 출시 전이라 작성일과 앱 적용일을 구분했습니다. 아이콘은 `ios/MoonGarden/Assets.xcassets/AppIcon.appiconset/icon.png`를 사용합니다.

| 정책 항목 | 확인한 구현 |
| --- | --- |
| 진행 상황, 일일 도전 갱신, 보상과 광고 간격 | `game/src/commonMain/kotlin/com/planetspoon/mahjong/`의 `Game.kt`, `Round.kt`, `Rewards.kt` |
| 기기 내 저장과 백업 | Android의 `MainActivity.kt`, `AndroidManifest.xml`, `res/xml/backup_rules.xml`과 iOS의 `MoonGardenApp.swift` |
| Google 광고 요청과 동의 설정 | 양쪽 앱의 `GameAds`와 `GamePanel`, 공용 `locale/Korean.kt`와 `locale/English.kt` |
| 광고 SDK와 권한 | `android/build.gradle.kts`와 병합된 출시용 매니페스트, `ios/project.yml`, `Info.plist`, 앱과 Google SDK의 `PrivacyInfo.xcprivacy` |

게임의 저장 데이터와 Google이 광고·동의 처리 중 수집하는 정보는 구분합니다. 광고 SDK나 AdMob의 개인정보 보호 메시지, 배포 지역, 추적 권한, 문의 처리 절차가 바뀌면 양쪽 언어의 본문과 스토어 공개 항목을 함께 검토합니다. 공개 전에는 실제 광고 파트너와 국외 처리 조건, 문의 접근 제한과 처리 후 삭제 방식이 안내와 일치하는지도 확인합니다.

## 두칸정원 정책의 근거

2026년 12월 31일 두칸정원(Two Cell Garden, `com.planetspoon.twocellgarden`)의 Android와 iOS 구현을 확인했습니다. 각 플랫폼의 Game과 Android GardenState에서 스테이지별 배치, 제외 표시, 남은 시간, 무료 힌트 사용과 완료 기록을 저장합니다. RewardAds와 GardenPanel에서 사용자가 선택한 힌트와 시간 연장에 한해 AdMob을 요청합니다. 설정 화면에서 한국어는 한국어 방침을, 나머지 앱 언어는 영어 방침을 엽니다.

`docs/app-ads.txt`에는 같은 광고 계정의 판매자 정보를 담았습니다. AdMob 인증에는 스토어에 적은 개발자 웹사이트 호스트의 루트에서도 이 파일을 제공해야 합니다. GitHub Pages의 프로젝트 하위 경로만으로는 루트에 게시되지 않습니다.

## 물꽃 퍼즐 정책의 근거

2026년 12월 31일 물꽃 퍼즐(WaterBloom, `com.planetspoon.waterbloom`)의 공용 Pond, Android MainActivity와 데이터 추출 규칙, iOS PlayScreen, 두 앱의 RewardAds를 확인했습니다. 기기에 판, 점수, 꽃 기록과 광고 이어하기 사용 여부를 저장합니다. 시작 시 Google UMP가 동의 상태를 갱신하며 막혔을 때 이용자가 선택해야 보상형 광고를 요청합니다. 게임 내 메뉴에서 한국어는 한국어 방침을, 그 외 언어는 영어 방침을 엽니다.

## 참고 자료

- [GitHub 공식 정적 사이트 워크플로](https://github.com/actions/starter-workflows/blob/main/pages/static.yml)
- [GitHub Pages 배포 소스 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pages 주소 및 접속 정보 처리](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Apple App Review Guidelines 5.1.1](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage)
- [Google Play 사용자 데이터 정책](https://support.google.com/googleplay/android-developer/answer/10144311?hl=ko)
- [Android Google Mobile Ads SDK의 데이터 처리](https://developers.google.com/admob/android/next-gen/privacy/play-data-disclosure)
- [iOS Google Mobile Ads SDK의 데이터 처리](https://developers.google.com/admob/ios/privacy/data-disclosure)
- [Android UMP 동의 관리](https://developers.google.com/admob/android/next-gen/privacy)와 [iOS UMP 동의 관리](https://developers.google.com/admob/ios/privacy)
- [Google 광고 로그의 보관과 익명 처리](https://policies.google.com/technologies/ads?hl=ko)
- [App Store Connect 개인정보처리방침 URL 등록](https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy/)
- [Obsidian의 요약 중심 개인정보 안내 구성](https://obsidian.md/privacy)
- [개인정보보호위원회 2026 개인정보 처리방침 작성지침](https://www.privacy.go.kr/front/bbs/bbsView.do?bbsNo=BBSMSTR_000000000049&bbscttNo=20885)
