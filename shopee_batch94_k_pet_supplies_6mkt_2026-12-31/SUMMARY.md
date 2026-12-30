# batch94 K-반려동물 비규제 용품 8종 — 소싱·이미지·Inset 바·CDN·드라이런 PASS 요약

작성 2026-12-31 03:40 KST · 상태: **게시 0건 · `dryrun` PASS까지만** · 산출물 `downloads/shopee_batch94_k_pet_supplies_6mkt_2026-12-31/` · 작업 `work/b94_build/` `work/b94_fetch/` `work/b94_upload/`

## 1. 결과 한 줄
**8종 × 6개국(SG·PH·MY·VN·BR·MX) = 48 SKU** · `publish_pipeline.py --dry-run` → **PASS (FAIL 0 · WARN 0 · exit 0)** · 이미지 72장 `render.py --strict` PASS(overflow 0 · guard 0) · 미끼 4종 `01.jpg` **AFTER Inset 바** 적용 후 업로드 · GitHub CDN `d742130` 72/72 HTTP 200.

## 2. 최종 라인업 (전 8종 Made in Korea · MOQ 1 · 비사료·비간식·비영양제·비화장품·비전기·비의료기기 — ANVISA/COFEPRIS/FDA 비규제)

| no | 역할 | 브랜드 · 상품 | 규격 | 국내가 | 국내 리뷰 | 카테고리 ID |
|---|---|---|---|---:|---:|---|
| 01 | 미끼 | 3651 팡팡 국내산 고양이 캣닢 쿠션 중형 | 1 pc · medium · catnip | 4,290원 | 699 · ★4.79 | 101928 (Dog & Cat Toys > Others) |
| 02 | 미끼 | 소중해 수제 삑삑이공 (손뜨개 공) | 1 pc · ≈7 cm · yarn | 8,000원 | 120 · ★4.99 | 101926 (Chew, Bones & Balls) |
| 03 | 미끼 | 숨숨일상 순면 강아지 터그놀이 장난감 | 1 pc · 100% cotton | 4,900원 | 275 · ★4.85 | 101926 (Chew, Bones & Balls) |
| 04 | 미끼 | 그로미펫 반려동물 실리콘 식기매트 ([국내산]) | 1 pc · silicone | 7,590원 | 82 (크림) | 100916 (Bowls & Feeders) |
| 05 | 본품 | 애니먼 천왕성시리즈 슬로우 실리콘 식기 1단 | 14 cm · KCC silicone | 19,900원 | 350 · ★4.95 | 100916 (Bowls & Feeders) |
| 06 | 본품 | 아가프라펫 킁킁문어 국산 실리콘 노즈워크 | 1 pc · silicone cap | 13,900원 | 100 · ★4.63 | 101928 (Dog & Cat Toys > Others) |
| 07 | 본품 | 와우한빛 신나라 식기매트 초대형 62×48cm | 62×48 cm · silicone | 16,020원 | 194 · ★4.87 | 100916 (Bowls & Feeders) |
| 08 | 본품 | 페스룸(PETHROOM) 실리콘 마사지 브러쉬 144 돌기 | 8×13.5×9 cm | 18,900원 | 51,639 · ★4.3 | 100929 (Pet Grooming > Hair Care) |

- **원산지 근거**: 01 3651 브랜드스토어 "3651 팡팡 **국내산** 고양이 캣닢 쿠션 중형" · 02 리스팅명 "수제 삑삑이공 **국산**" · 03 리스팅명 "**국산 순면** 강아지 터그놀이" · 04 리스팅명 "**[국내산]**그로미펫 … 실리콘 식기매트" · 05 애니먼 공식몰 "100% 국내 생산 KCC 프리미엄 실리콘" + 유통 상품고시 제조국 국산 · 06 리스팅명 "아가프라펫 킁킁문어 **국산 실리콘**", 마켓 리스팅 "국내생산" · 07 제조사 와우한빛 공식 "전제품 100% 국내생산", 리스팅명 "국산 … 신나라 식기매트" · 08 브랜드(비엠스마일) 공식·리스팅 "100% 국내산 실리콘 144개 돌기".
- **Track D(BR·MX 비규제 틈새)**: 8종 전부 사료·간식·영양제·화장품·전기·의료기기 아님 → ANVISA/COFEPRIS/INMETRO 사전등록 대상 아님 → BR·MX 포함 6개국 (logistics BR 98002 · MX 108005).
- **제외(직접 확인)**: 뚜뚜펫 카샤카샤 붕붕 낚시대(원산지 **일본**, CattyMan) · 옙퍼피 트라이퍼즐(제조국 **중국산**) · PUPPING 실리콘 보울(중국 제조) · 펫펍 청정 브러쉬(제조국 **중국**) · 펫모닝 FUR MOUSE(중국) · 마단 핀브러쉬(원산지 **대만**) · 멍멍군나비양 라텍스 공(중국) · 유일앤펫 참참볼 슬로우식기(도자기=깨짐 위험으로 보류) · 펫스츄리 이름표(커스텀 자수 옵션 다수) · 어폼포펫 스테인리스 펫테이블(도자기·중량 과대) · 기존 라이브 펫 8종(Freedog 하네스·체인/와이어 리드줄·Foldable Dog Water Dispenser·Pomeo 우비·PETDESIGN 바디슈트·ARICAT 캣 셔츠·배변봉투)과 중복 회피.
- **라이브 2,540 SKU(`work/b90_fetch/live_items90.json`, 6개국)와 겹치는 품명 0건.**

## 3. 가격·마진 (6개국 48 SKU)
- **미끼 24건 전부 `1번 방식`** — 정상 순익 +3,501~+4,296 / Discount 할인율 30.1~50.0%(50% 상한 조정 4건: 01 SG·MY·VN, 03 VN · 2번 방식 전환 0건) / 90일 순익 **+25~+1,581원 전건 양수**. Discount `EB Bait B94 Pet`, `purchase_limit=1`, `item_promotion_stock=15`, `end_time=1806332400`.
  - 01: SG 11.9→6.9 · PH 549→279 · MY 34.9→17.9 · VN 242,000→121,000 · BR 49.9→27.9 · MX 219→139
  - 02: 15.9→9.9 · 769→459 · 48.9→27.9 · 337,000→186,000 · 67.9→42.9 · 279→179
  - 03: 11.9→6.9 · 579→309 · 36.9→18.9 · 258,000→129,000 · 52.9→30.9 · 229→139
  - 04: 15.9→9.9 · 769→459 · 48.9→27.9 · 336,000→185,000 · 74.9→48.9 · 299→209
- **본품 24건 전부 Add-on Sub 5% 후 순익 ≥ +3,500** (최저 05 PH +3,504 · 최고 08 SG +4,277). Add-on `EB Addon B94 Pet 5%`, 6개국 Main 01~04 / Sub 05~08, end 1806332400.
  - 05: SG 32.9/30.9 · PH 1,599/1,519 · MY 102.9/96.9 · VN 694,000/659,000 · BR 148.9/140.9 · MX 549/519
  - 06: 24.9/22.9 · 1,199/1,139 · 76.9/72.9 · 522,000/495,000 · 106.9/100.9 · 419/389
  - 07: 32.9/30.9 · 1,539/1,459 · 98.9/93.9 · 652,000/619,000 · 202.9/191.9 · 659/619
  - 08: 31.9/29.9 · 1,529/1,449 · 96.9/91.9 · 659,000/626,000 · 134.9/127.9 · 509/479
- 고시환율 비율 0.950~1.521(허용 0.85~2.00) · `work/cost_map_1229b.json` 미사용.
- 현지어 24건: VN 8 · BR(pt-BR) 8 · MX(es-MX) 8 (제목 120자 한도 내: VN 106~118 · BR 105~119 · MX 104~119 — dryrun PASS).

## 4. 이미지·Inset 바·CDN
- `render.py --strict` PASS: 8종 72장 · overflow 0 · guard 0 · 태극 로고(`thumb_v3`)·`MADE IN KOREA` 배지 1회·구형 EB 로고 0 · 썸네일 **중앙 1컷 단품**.
- 미끼 4종 `01.jpg` AFTER Inset 바 (`#B02438` y896~900 + `#11141A` y900~980, Inter SemiBold 30 white @ (500,940)):
  `HOT PICK · CATNIP CUSHION` / `HOT PICK · CROCHET SQUEAK BALL` / `HOT PICK · COTTON TUG ROPE` / `HOT PICK · SILICONE FEEDING MAT`
- `00_comparison_thumbs_vs_sample.jpg` 직접 `read_file` 눈 검수 완료 (4종 바 정상·잘림 0, 02 배지 ★→글자 교체 확인).
- Shopee media space 72장 업로드(바 적용 후 파일 그대로) → `shopee_image_ids.json`·`metadata.json` 반영. 미끼 01.jpg ID:
  01 `sg-11134201-82580-mxctzulz2olu1f` · 02 `sg-11134201-8259u-mxctzww3kvmm9e` · 03 `sg-11134201-825av-mxctzzdu19g38b` · 04 `sg-11134201-82590-mxcu01i78fml20`
- GitHub CDN: `mhj4011-lang/ebtrading-shopee-images` 이미지 커밋 `d742130` · `image_urls.json` **72/72 HTTP 200** (`url_check.json`).

## 5. 드라이런 (`gate_dryrun.log`)
PASS — FAIL 0 · WARN 0 · exit 0 · 48 SKU(SG 8·PH 8·MY 8·VN 8·BR 8·MX 8) · Add-on 6개국 Main4/Sub4 · 현지어 VN 8·BR 8·MX 8 → 재검증 큐 24건 예정 · 라이브 API 호출 0회 · 샵 카테고리 그룹 6개 `Pet Supplies & Toys`.

## 6. 남은 일 (게시는 사용자 승인 후)
1. 사용자 컨펌(8종 라인업 · 가격표 · BR·MX 포함) → 승인 시 `python3 work/shopee_api/publish_pipeline.py --spec downloads/shopee_batch94_k_pet_supplies_6mkt_2026-12-31/publish_spec.json` 라이브 게시 → Discount `EB Bait B94 Pet` · Add-on `EB Addon B94 Pet 5%` · 샵 카테고리 `Pet Supplies & Toys`.
2. 발주 전 실측: 무게·치수 전부 추정치. 특히 07(600 g billed, 62×48cm 롤 포장 추정)·05(190 g)·08(140 g).
3. 현지 Shopee/Lazada 가격 앵커는 이번 배치에서 실측하지 않음 — 게시 전 앱 검색 확인 권장(특히 05 S$32.9 · 07 S$32.9 · 08 S$31.9).
4. BEP에 붙은 50% 상한 할인가: 01 SG/MY/VN, 03 VN — 90일 혜택 종료(2027-03-30) 전 재가격 필수.
5. 상세 근거·제외 목록은 `sourcing_report.md`.

## 7. 미해결·주의
- **08 상품명**: 가드가 'healing'을 의료 금지어로 차단하므로 카피·제목은 "PETHROOM Silicone Massage Brush"로 표기. 실제 패키지 사진에 브랜드 라인명(HEALING)이 인쇄돼 있음(이미지 텍스트는 가드 스캔 대상 아님).
- **04·07 사진**: 사진에 함께 보이는 밥그릇·받침대·장난감은 미포함임을 `note`·현지어 설명에 명시.
- **08 원산지**: 브랜드(비엠스마일)는 국내 기업, 리스팅·브랜드 설명 "100% 국내산 실리콘" 기준. 완제품 조립 국가는 별도 표기 미확인.
- **04 사이즈**: 판매처가 치수를 표기하지 않아 카피에 치수를 단정하지 않음(사진 기준 표준 식기매트).
- **07 무게**: 실측 없이 600 g·45×10×8cm 롤 포장 추정 — SLS·BR 가격(202.9)에 민감하므로 발주 전 실측 필요.
- 01 사진은 3색 라인업 컷(단품 컷 없음)을 대표컷으로 사용 — 색상 랜덤 안내.
