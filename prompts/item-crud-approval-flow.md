# 실행 프롬프트: 상품 등록/수정/삭제 시퀀스 flow 문서 작성 (승인/미승인 프로세스 포함)

> 이 문서는 AI 코딩 에이전트가 그대로 실행하는 프롬프트다.

## 1. 요구사항

**목적:** 비개발자(기획·운영 담당자)가 읽고 이해할 수 있는 "상품 등록/수정/삭제 및 상품 변경항목별 승인/미승인 프로세스" 시퀀스 flow 문서를 만든다.

**동작 명세:**
- 입력:
  - 분석 대상 코드 — 섹션 2 「분석 대상 파일」 목록의 파일들 (상품 서비스, 변경 분석기, 컨트롤러, SQL 매퍼)
  - 스타일 예시 — 아래 「예시 다이어그램 스타일」 (애드웰 상품 동기화 mermaid 다이어그램)
  - 문서 구성 참고 — `docs/카테고리-판매업체-연동-flow.md` (한눈에 보기 → 시퀀스 다이어그램 → 단계별 설명 → 부록 구성)
- 처리: 분석 대상 코드에서 상품 등록/수정/삭제/승인/반려/채널 동기화 흐름을 확인하고, mermaid 시퀀스 다이어그램과 비개발자용 한국어 설명으로 정리한다.
- 출력: `docs/상품-등록수정삭제-승인-flow.md` 파일 1개 (신규 생성). 코드 수정 없음.

**예시 다이어그램 스타일 (이 스타일을 따를 것):**
- participant 이름은 한글 (예: `participant 판매자`, `participant 애드굿즈 as 애드굿즈<br>(관리자 시스템)`)
- 핵심 요청(사용자 액션, 외부 API 호출)에 `⭐️` 접두어
- 분기는 `alt/else` 블록, 구간 설명은 `note over`
- 참고 원문: 사용자 제공 애드웰 상품 동기화 다이어그램 (`docs/카테고리-판매업체-연동-flow.md`의 시퀀스 다이어그램도 동일 스타일)

**수용 기준:**
- [ ] `docs/상품-등록수정삭제-승인-flow.md` 파일이 존재한다.
- [ ] ` ```mermaid ` + `sequenceDiagram` 코드블록이 1개 이상 포함된다.
- [ ] 다이어그램 participant에 다음 5개 역할이 모두 등장한다: 판매자(입점관리자), 통합관리자, 애드굿즈 시스템, 데이터 저장소(DB), 판매업체(애드웰 채널).
- [ ] 다음 8개 흐름이 다이어그램에 모두 표현된다:
  1. 판매자 상품 등록 신청 → 승인대기(상태값 20)
  2. 자동승인 판매자(승인 유형=자동)의 등록 → 즉시 승인(상태값 1) 분기
  3. 판매자 상품 수정 — 승인 필요 항목(가격 등) 변경 시 → 수정 승인대기(상태값 30) + 상품 비공개 전환
  4. 판매자 상품 수정 — 미승인 항목(상품명 등)만 변경 시 → 승인 없이 즉시 반영 분기
  5. 관리자 승인 → 승인완료(상태값 1) + 상품 공개 전환
  6. 관리자 반려 → 등록반려(상태값 21) 또는 수정반려(상태값 31), 채널 전송 없음
  7. 상품 삭제 → 삭제 상태(상태값 99)로 표시 (데이터를 실제로 지우지 않는 소프트 삭제)
  8. 승인 완료/즉시 반영 후 판매업체(애드웰 채널)로 변경 내용 전송 — 기본정보/상세정보/삭제 3종을 변경 유형에 따라 구분 전송
- [ ] 변경항목 3분류(승인 필요 / 미승인 / 배송·상세)별 실제 항목 목록이 비개발자 용어로 표에 정리된다. (예: `salePrice` → "판매가", 코드 필드명은 표에 쓰지 않음)
- [ ] 상품 상태값 7종(1, 20, 21, 30, 31, 2, 99)이 상태명·설명과 함께 표에 정리된다.
- [ ] 「한눈에 보기」 요약 절과 「단계별 설명」 절이 포함된다.
- [ ] 부록에 개발자 참고용 코드 위치 표(구분 | 파일)가 포함된다.
- [ ] 본문(부록 제외)에 영문 클래스명·메서드명·DB 컬럼명이 0회 등장한다. (상태값 숫자와 한글 용어만 사용)

**범위 밖:**
- 소스 코드(.java/.xml) 및 기존 docs 문서 수정
- 판매자 가격변경 신청(ItemSaleEdit) 별도 flow — 본 문서에서 다루지 않음 (필요 시 별도 문서)
- 쇼핑몰 프론트(Nuxt) 화면의 상품 노출·검색 로직
- 재고/주문/정산 flow, 채널 전송 실패 재시도 배치의 내부 상세 (전송 성공/실패 표시까지만 다룸)

## 2. 개발디테일

**건드릴 파일:**
- `docs/상품-등록수정삭제-승인-flow.md` — 신규 생성 (유일한 산출물)

**분석 대상 파일 (읽기 전용 — 문서의 모든 흐름은 아래 파일에서 확인 가능해야 함):**
- `saleson-common/src/main/java/saleson/domains/item/application/ItemService.java`
  - `insertItem()` (라인 ~1005): 등록. 판매자의 승인 유형(`seller.itemApprovalType`)이 `"1"`(운영자 승인)이면 상태 20+비공개, `"2"`(자동승인)이면 상태 1+공개
  - `updateItem()` (라인 ~1308): 수정. 변경 분석 후 승인 필요 항목 변경이면 상태 30+비공개, 아니면 상태 1 유지
  - `processItems()` (라인 ~1101): 변경 분석 → PublishType별 채널 동기화 후보 분류 → `publishGrouped()`
  - `publishItemSync()` / `publishItemDetailSync()` / `publishItemDelete()` (라인 312~416): AsyncTask 발행 (`TaskType.CHANNEL_ITEM_SYNC` / `CHANNEL_ITEM_DETAIL_SYNC` / 삭제)
  - `updateItemApproval()` (라인 ~2169): 관리자 승인 — 상태 1, 공개 Y, 승인 이력 기록
  - `updateListData(processType='reject')`: 반려 — 상태 21/31, 비공개, 반려 메시지 누적, 채널 전송 없음
  - `deleteListData()` (라인 ~2127): 삭제 — 상태 99 + 판매자상품코드에 타임스탬프 덧붙임(소프트 삭제), 채널 삭제 이벤트 발행
- `saleson-common/src/main/java/saleson/domains/item/application/ItemChangeAnalyzer.java`
  - `analyze()` (라인 151): 변경 필드를 3분류 — `approvalFields`(channelCode, taxType, salePrice, itemPrice, supplyPrice, optionPrice, optionCostPrice, itemOptionFlag, itemOptionType), `basicFields`(categoryIds, itemName, brandId, itemKeyword, soldOut, optionSoldOutFlag, itemDetailImageFiles, itemOptionTitle1~3, optionName1~3), `detailFields`(deliveryType, deliveryCompanyId, shipmentId, shippingExtraCharge1~2, shippingType, shipping, shippingFreeAmount, shippingItemCount, itemReturnFlag, shipmentReturnType, shipmentReturnId, shippingReturn)
  - `getPublishType()` (라인 55): 분류 결과 → `PublishType`(NONE / SYNC_ONLY / DETAIL_ONLY / SYNC_AND_DETAIL) 결정
- `saleson-common/src/main/java/saleson/common/enumeration/PublishType.java` — 동기화 유형 enum
- `saleson-backoffice/src/main/java/saleson/domains/item/api/ItemManagerController.java` — 통합관리자 진입점 (`createAction`/`editAction`/`sellerItemApproval` 라인 ~575/`updateListData`/`deleteListData`)
- `saleson-backoffice/src/main/java/saleson/domains/seller/api/SellerItemController.java` — 입점관리자 진입점 (`ItemManagerController` 상속, `listPending` 라인 ~314)
- `saleson-common/src/main/resources/sqlmapper/mysql/item-mapper.xml`
  - `updateItemApprovalByListParam` (라인 ~2995): 승인 UPDATE (OP_ITEM.DATA_STATUS_CODE, DISPLAY_FLAG)
  - `deleteItem` (라인 ~3051): 소프트 삭제 UPDATE (DATA_STATUS_CODE='99', ITEM_USER_CODE에 타임스탬프 추가)
- `docs/카테고리-판매업체-연동-flow.md` — 문서 구성·문체 참고 (수정 금지)

**산출물 문서 구조 (이 목차 그대로):**
```markdown
# 상품 등록/수정/삭제와 승인 프로세스 Flow
(소개 1~2문장: 무엇을 정리한 문서인지)
## 한눈에 보기
(불릿 4~6개: 승인 유형 2가지, 변경항목 3분류의 의미, 삭제는 소프트 삭제, 채널 전송)
## 상품 상태값 정리
(표: 상태값 | 상태명 | 설명 — 1, 20, 21, 30, 31, 2, 99 총 7행)
## 어떤 항목을 바꾸면 승인이 필요한가
(표: 분류 | 항목 | 변경 시 처리 — 승인 필요/미승인/배송·상세 3분류, 항목은 한글 용어)
## 시퀀스 다이어그램
(mermaid sequenceDiagram 1개: 등록 → 수정(승인 필요/불필요 분기) → 승인/반려 → 삭제 → 채널 전송 순)
## 단계별 설명
### 1단계. 판매자가 상품을 등록 신청
### 2단계. 판매자가 상품을 수정 — 무엇을 바꿨는지에 따라 갈림
### 3단계. 관리자가 승인 또는 반려
### 4단계. 상품 삭제
### 5단계. 판매업체(채널)로 변경 내용 전송
## 부록: 개발자 참고 (코드 위치)
(표: 구분 | 파일 — 위 「분석 대상 파일」 기반)
```

**구현 접근 (순서):**
1. 「분석 대상 파일」의 각 메서드를 Read로 직접 확인해 위 요약과 코드가 일치하는지 검증한다. (불일치 시 코드가 정답 — 문서는 코드 기준으로 작성)
2. 산출물 문서 구조 목차대로 `docs/상품-등록수정삭제-승인-flow.md`를 작성한다. 다이어그램은 섹션 1 「예시 다이어그램 스타일」을 따른다.
3. 섹션 4의 검증 명령을 실행해 수용 기준 충족을 확인한다.

**기존 코드 활용:**
- `docs/카테고리-판매업체-연동-flow.md` — 문체(존댓말 "~합니다"), 표 형식, 「한눈에 보기」/「단계별 설명」/「부록」 구성을 그대로 차용
- 기술 용어 → 비개발자 용어 치환 규칙 (본문 전체 적용):
  - DATA_STATUS_CODE → "상품 상태값", DISPLAY_FLAG → "공개 여부"
  - salePrice/itemPrice/supplyPrice → "판매가/정가/공급가", taxType → "과세 구분", channelCode → "판매 채널"
  - AsyncTask 발행 → "전송 작업 목록에 기록", Redis/캐시 → "임시 보관 데이터"
  - soft delete → "데이터를 지우지 않고 '삭제됨' 표시만 남김"

## 3. 제약사항

**하지 말 것:**
- `.java`, `.xml`, `.gradle`, `.yml` 등 소스·설정 파일 수정 금지 (Read만 허용)
- 기존 `docs/` 문서 3개(굿스플로-연동-flow.md, 카테고리-판매업체-연동-flow.md, 260212.회의.md) 수정 금지
- 코드에서 확인되지 않은 흐름을 창작해 넣지 않는다 — 문서의 모든 단계·분기는 섹션 2 「분석 대상 파일」의 코드에 대응해야 하며, 코드에서 확인 불가한 내용은 문서에 쓰지 않고 완료 보고에 "확인 불가 항목"으로 남긴다
- 빌드/테스트/서버 구동(`./gradlew ...`) 실행 금지 (문서 작업에 불필요)
- git commit/push 금지

**지킬 규칙:**
- 다이어그램: 섹션 1 「예시 다이어그램 스타일」 4개 규칙(한글 participant, ⭐️ 핵심 요청, alt/else 분기, note over 구간 설명) 전부 적용
- 문체: `docs/카테고리-판매업체-연동-flow.md`와 동일한 존댓말 서술체("~합니다")
- 본문(부록 제외)은 섹션 2의 「기술 용어 → 비개발자 용어 치환 규칙」을 따르고, 영문 식별자를 쓰지 않는다
- 코드와 문서가 다르면 코드가 정답 (이 프롬프트의 요약이 아니라 실제 코드 기준으로 작성)

**경계값:**
- mermaid `sequenceDiagram` 블록: 정확히 1개 (등록/수정/삭제를 한 다이어그램 안에서 note over로 구간 구분)
- 표: 최소 3개 (상태값 7행 / 변경항목 3분류 / 부록 코드 위치)
- 문서 분량: 100~250줄 (기존 flow 문서 2개가 130~147줄 — 같은 규모 유지)
- 다이어그램 participant: 5~7개 (섹션 1의 필수 5개 + 필요 시 최대 2개 추가)

**의존성:** 신규 라이브러리·도구 설치 금지. mermaid 렌더링 검증이 필요하면 `npx -y @mermaid-js/mermaid-cli`처럼 일회성 실행만 허용.

## 4. 테스트방법

**검증 명령:**
```bash
FILE="docs/상품-등록수정삭제-승인-flow.md"

# 1. 파일 존재
ls "$FILE"

# 2. mermaid 시퀀스 다이어그램 정확히 1개
grep -c '^```mermaid' "$FILE"        # 기대: 1
grep -c 'sequenceDiagram' "$FILE"    # 기대: 1 이상

# 3. 예시 스타일 요소 존재
grep -c '⭐️' "$FILE"                # 기대: 2 이상 (핵심 요청 표시)
grep -c '^alt \|^else' "$FILE"       # 기대: 2 이상 (분기 블록)
grep -c 'note over' "$FILE"          # 기대: 2 이상

# 4. 상태값 7종 전부 언급
for c in "20" "21" "30" "31" "99"; do grep -q "$c" "$FILE" && echo "OK $c" || echo "MISSING $c"; done
# 기대: MISSING 0건 (상태값 1, 2는 표에서 함께 확인)

# 5. 표 3개 이상 (마크다운 표 구분행 기준)
grep -cE '^\|[-: |]+\|$' "$FILE"     # 기대: 3 이상

# 6. 분량
wc -l < "$FILE"                      # 기대: 100~250

# 7. 본문(부록 이전)에 영문 식별자 0회
awk '/^## 부록/{exit} {print}' "$FILE" \
  | grep -nE '[A-Za-z_]+(Service|Controller|Analyzer|Mapper|Handler)\b|DATA_STATUS|DISPLAY_FLAG|ITEM_USER_CODE|salePrice|itemPrice|supplyPrice|taxType|channelCode|PublishType|AsyncTask'
# 기대: 출력 0줄 (exit code 1)
```

**통과 기준:** 위 7개 검사가 모두 "기대" 값과 일치하면 통과. 하나라도 어긋나면 문서를 수정 후 재실행.

**엣지케이스 (문서 내용에 반드시 표현될 것 — grep으로 확인):**
- [ ] 자동승인 판매자 분기 — `grep -c '자동승인' "$FILE"` 기대: 1 이상 (등록 즉시 공개되는 경우가 다이어그램 alt 분기와 본문에 존재)
- [ ] 미승인 항목만 수정 시 승인 절차 없이 반영 — `grep -c '승인 없이' "$FILE"` 기대: 1 이상 (또는 동일 의미 문구; 승인대기로 가지 않는 경로가 명시)
- [ ] 반려 시 채널 미전송 — `grep -c '반려' "$FILE"` 기대: 2 이상이며, 반려 흐름에 "판매업체(채널)에는 전송되지 않"는다는 문장 존재
- [ ] 소프트 삭제 — `grep -c '삭제됨' "$FILE"` 기대: 1 이상이며, "데이터를 실제로 지우지 않"는다는 설명 존재
- [ ] 수정 승인대기 중 상품 비공개 전환 — 상태값 30과 "비공개(숨김)" 처리가 같은 흐름 안에 함께 서술

**수동 확인:**
1. mermaid 렌더링: 다이어그램 블록을 IntelliJ Markdown 프리뷰(또는 https://mermaid.live)에 넣어 문법 오류 없이 렌더되는지 확인. 오류 시 해당 라인 수정.
2. 비개발자 가독성: 본문을 처음부터 끝까지 읽으며 개발 지식 없이 이해되지 않는 문장(영문 용어, 설명 없는 축약어)이 있으면 섹션 2의 치환 규칙으로 교체.
