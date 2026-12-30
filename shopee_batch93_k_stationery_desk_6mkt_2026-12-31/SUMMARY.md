# batch93 K-문구·데스크테리어·오피스·다꾸 8종 — 소싱·이미지·Inset 바·CDN·드라이런 PASS 요약

작성 2026-12-31 KST · 상태: **게시 0건 · `dryrun` PASS까지만** · 산출물 `downloads/shopee_batch93_k_stationery_desk_6mkt_2026-12-31/` · 작업 `work/b93_build/` `work/b93_fetch/` `work/b93_upload/`

## 1. 결과 한 줄
**8종 × 6개국(SG·PH·MY·VN·BR·MX) = 48 SKU** · `publish_pipeline.py --dry-run` → **PASS (FAIL 0 · WARN 0 · exit 0)** · 이미지 72장 `render.py --strict` PASS(overflow 0 · guard 0) · 미끼 4종 `01.jpg` **AFTER Inset 바** 적용 후 업로드 · GitHub CDN `9397e3b` 72/72 HTTP 200.

## 2. 최종 라인업 (전 8종 Made in Korea · MOQ 1 · 비화장품·비전기·비식품·비의약품 — ANVISA/COFEPRIS/FDA 비규제)

| no | 역할 | 브랜드 · 상품 | 규격 | 국내가 | 국내 리뷰 | 카테고리 ID |
|---|---|---|---|---|---:|---|
| 01 | 미끼 | PANTANO A4 고투명 포토카드 앨범 속지 9포켓 10매입 | A4 · 9 pockets(3×3)/sheet · 10 sheets | 2,600원 | 15,487 · ★4.91 | 100743 (Photo Albums) |
| 02 | 미끼 | GOGOGALLAE 국산 자석 미니 화이트보드판 | 17×24cm · stand + magnet back · 1 pc | 6,900원 | 753 · ★4.77 | 101343 (Writing Boards & Board Stands) |
| 03 | 미끼 | MUNHWA(문화산업) A4 고주파 클립보드 F612-7 | A4 · holds 120 sheets · PVC hardboard · wire clip + pen holder | 780원 | 209 · ★4.87 | 101343 (Writing Boards & Board Stands) |
| 04 | 미끼 | FLAITO 플라이토 실리콘 손가락 북마크 | 1 pc · soft silicone · 5 colours | 1,600원 | 231 · ★4.84 | 101371 (Bookmarks) |
| 05 | 본품 | TOBIMEMORY 국산 포켓앨범 264매 3x5 (무지 화이트) | 31.4×29.8cm · 24 sheets · 132 pockets · 264 photos | 10,500원 | 5,066 · ★4.79 | 100743 (Photo Albums) |
| 06 | 본품 | SYSMAX 국산 나무독서대 소형 280190 | 30.2×21.3×4.2cm · MDF · foldable · angle adjustable · 2 page clips | 15,700원 | 954 · ★4.82 | 101258 (Desk Organizers) |
| 07 | 본품 | LUCALAB 루카랩 2027 MMM 미니 탁상 캘린더 | 100×155mm · 30 pages · 2027 Jan–Dec · paper · spiral | 5,520원 | 60 · ★4.9 | 101355 (Calendars) |
| 08 | 본품 | FROM MY FRIENDS 프레임 패브릭 북커버 | standard (A5/B6) · fabric · 1 pc | 19,000원 | 312 · ★4.88 | 101372 (Book Covers) |

- **Track C (SNS 바이럴 · 텐바이텐/29CM/핫트랙스)**: 07 루카랩(텐바이텐·29CM·핫트랙스 판매, 2027 플랜더 와디즈 5회 연속 5천만원 펀딩), 08 프롬마이프렌즈(핫트랙스·29CM·사은품 인기), 06 시스맥스(국내 최대 사무용품 브랜드), 04 플라이토(29CM·W컨셉·LF몰).
- **Track D (BR·MX K-스터디/덕질 비규제 틈새)**: 01 판타노 포토카드 속지(15,487 리뷰) · 05 포켓앨범(포토카드/포토인생 네컷) · 02 미니 화이트보드(할일·스터디) · 03 클립보드(학원·오피스) — 전부 비규제 품목으로 BR·MX 포함 6개국(logistics BR 98002 · MX 108005).
- **제외(원산지 중국·중복·원산지 미확인 등)**: 팝콘게임즈 포토카드 슬리브(리뷰 21,761 → 원산지 **중국**), 매드스탬프 네컷 앨범(중국), 루나랩 데스크 오거나이저(중국 OEM), 루카랩 2027 플랜더(텐바이텐 고시 원산지 **중국** — MMM 캘린더만 한국), 프롬미투미 가죽 라운드 트레이(FENICE 제품·라이브 FENICE 데스크 트레이와 중복), SYSMAX 올리오 미니서랍(1.3kg)·데스크테리어 오거나이저(중량 과다), 루나랩·이미소집·톤랜드·김창작(원산지 미확인), 판타노 포켓몬 속지(포켓몬 IP 표기), ICONIC/MONOLIKE/INDIGO/양지사 2027 다이어리(라이브·기존 배치 중복), 모트모트·오브리즈(라이브 중복). 상세 `sourcing_report.md`.
- 라이브 2,540 SKU(`work/b90_fetch/live_items90.json`, 6개국) 및 batch75~92와 겹치는 품명 0건.

## 3. 가격·마진 (6개국 48 SKU)
- **미끼 24건 전부 `1번 방식`** — 정상 순익 +3,503~+5,202 / Discount 할인율 32.4~50.0% (50% 상한 조정 13건, 2번 방식 전환 0건) / 90일 순익 +37~+3,111원 **전건 양수**. Discount `EB Bait B93 Desk`, `purchase_limit=1`, `item_promotion_stock=15`, `end_time=1806332400`.
  - 01: SG 10.9→5.9 · PH 479→249 · MY 31.9→16.9 · VN 214,000→107,000 · BR 57.9→34.9 · MX 239→159
  - 02: 15.9→8.9 · 739→439 · 47.9→26.9 · 324,000→176,000 · 78.9→51.9 · 309→209
  - 03: 9.9→5.9 · 429→219 · 27.9→14.9 · 191,000→96,000 · 55.9→28.9 · 229→139
  - 04: 7.9→4.9 · 369→189 · 22.9→11.9 · 169,000→85,000 · 31.9→16.9 · 159→89
- **본품 24건 전부 Add-on Sub 5% 후 순익 ≥ +3,500** (최저 08 PH/SG/VN +3,507 · 최고 05 SG +4,198). Add-on `EB Addon B93 Desk 5%`, 6개국 Main 01~04 / Sub 05~08, end 1806332400.
  - 05 본품/Sub: SG 23.9/21.9 · PH 1,079/1,019 · MY 69.9/65.9 · VN 465,000/441,000 · BR 130.9/123.9 · MX 469/439
  - 06: 30.9/28.9 · 1,449/1,369 · 93.9/88.9 · 623,000/591,000 · 175.9/166.9 · 599/569
  - 07: 13.9/12.9 · 679/639 · 43.9/40.9 · 295,000/280,000 · 65.9/61.9 · 279/259
  - 08: 30.9/28.9 · 1,519/1,439 · 96.9/91.9 · 658,000/625,000 · 131.9/124.9 · 499/469
- 고시환율 비율 0.912~1.674(허용 0.85~2.00) · `work/cost_map_1229b.json` 미사용.
- 현지어: VN 8건 · BR(pt-BR) 8건 · MX(es-MX) 8건 = 24건 (제목 120자 한도: VN 102~112 · BR 98~114 · MX 94~113 — dryrun PASS).
- 샵 카테고리 그룹 6개 `Stationery & Desk Decor`.

## 4. 이미지·Inset 바·CDN
- `render.py --strict` PASS: 8종 72장 · overflow 0 · guard 0 · 태극 로고(`thumb_v3`)·`MADE IN KOREA` 배지 1회·구형 EB 로고 0 · 썸네일은 **중앙 1컷 단품**(좌우 유사컷 없음).
- 미끼 4종 `01.jpg` AFTER Inset 바 (`#B02438` y896~900 + `#11141A` y900~980, Inter SemiBold 30 white @ (500,940)):
  `HOT PICK · 9-POCKET REFILL 10 SHEETS` / `HOT PICK · MAGNETIC MINI WHITEBOARD` / `HOT PICK · A4 CLIPBOARD F612-7` / `HOT PICK · SILICONE FINGER BOOKMARK`
- `00_comparison_thumbs_vs_sample.jpg` 직접 `read_file` 눈 검수 완료 (바 4종 정상, 잘림 0).
- Shopee media space 72장 업로드 → `shopee_image_ids.json`·`metadata.json` 반영. 미끼 01.jpg ID:
  01 `sg-11134201-825a7-mxctq1ex1068ad` · 02 `sg-11134201-82592-mxctq3l5ui3j00` · 03 `sg-11134201-82587-mxctq5u09tzq24` · 04 `sg-11134201-825a7-mxctq7z7a61s17`
- GitHub CDN: `mhj4011-lang/ebtrading-shopee-images` commit `9397e3b` · `image_urls.json` **72/72 HTTP 200**.

## 5. 드라이런 (`gate_dryrun.log`)
PASS — FAIL 0 · WARN 0 · exit 0 · 48 SKU(SG 8·PH 8·MY 8·VN 8·BR 8·MX 8) · Add-on 6개국 Main4/Sub4 · 현지어 VN 8·BR 8·MX 8 → 재검증 큐 24건 예정 · 라이브 API 호출 0회.

## 6. 남은 일 (게시는 사용자 승인 후)
1. 사용자 컨펌(8종 라인업 · 가격표 · BR·MX 포함) → 승인 시 `python3 work/shopee_api/publish_pipeline.py --spec downloads/shopee_batch93_k_stationery_desk_6mkt_2026-12-31/publish_spec.json` → Discount `EB Bait B93 Desk` · Add-on `EB Addon B93 Desk 5%` · 샵 카테고리 `Stationery & Desk Decor`.
2. 발주 전 실측: 무게·치수는 전부 추정치(01 90g · 02 180g · 03 160g · 04 20g · 05 350g · 06 400g · 07 120g · 08 120g). 특히 06 독서대(포장 30.2×21.3×4.2cm, billed 460g)와 05 앨범(billed 350g)은 실측 후 발주.
3. 현지 Shopee/Lazada 가격 앵커는 이번 배치에서 실측하지 않음 — 게시 전 앱 검색으로 확인 권장(특히 06 S$30.9 · 08 S$30.9 · 05 S$23.9).
4. BEP·50% 상한에 붙은 할인가: 01 SG/PH/MY/VN, 03 SG/PH/MY/VN, 04 SG/PH/MY/VN/BR — 90일 혜택 종료(2027-03-30) 전 재가격 필수.
5. 상세 근거·제외 목록은 `sourcing_report.md`.

## 7. 미해결·주의
- **원산지 근거**: 01·02는 국내 리스팅 제목의 `국산` 표기(+판타노 국산 고투명 속지 라인), 03 문화산업은 오피스디포·오너클랜·에누리 고시 `대한민국`, 04 플라이토는 W컨셉·29CM·LFmall 고시 `대한민국`, 05 토비메모리는 G마켓 고시 `국산(서울 노원구)`, 06 시스맥스는 오피스디포 `대한민국`·오너클랜 `국내 경기 양주시`, 07 루카랩 MMM은 텐바이텐 고시 `한국`, 08 프롬마이프렌즈는 29CM 고시 `대한민국`.
- **사진 원본**: 02 는 리스팅 원본이 1장(합성컷)뿐이라 보드별 크롭(약 380px) → 900px 확대, 03·04·06·07 일부도 640~700px 크롭 → 900px 확대라 실물 추가 촬영 권장. 01 사진에는 리스팅 원본의 아이돌 포토카드(팬 사용 예시)가 들어 있음 — 교체 원하면 실사진 촬영 필요.
- **인지도**: Shopee Mall 공식몰 유무는 전 6개국 미확인.
