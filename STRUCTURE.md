# STRUCTURE — soonsu-sample (순수왁싱 SOONSU WAXING)

배포: https://soonsu-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Sticker Zine」 | ✅ |
| ss-logo-v01.png | 로고 하트(img 921677578 · 검은색만 · 바탕 · 글자 · 반짝이 투명) 720×670 | ✅ |
| ss-ba-{fullface·brow1·brow2·nape1·nape2·nape3}-{b·a}-v01.webp | 전후 사진 12장(카드에서 사진만 · 높이 760) | ✅ |
| ss-fraunces-v01.woff2 | Fraunces 800(opsz144 · SOFT0 · WONK1) ASCII 서브셋 · 영문 제목 | ✅ |
| ss-mono-v01.woff2 · ss-mono-b-v01.woff2 | Space Mono 400 · 700 ASCII 서브셋 · 라벨 | ✅ |
| ss-pretendard-v01.woff2 | Pretendard 400–800 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-ss-v01.jpg | 공유 이미지 1200×630(점무늬 · 하트 · 체커) | ✅ |
| favicon-ss-v01.png | 파비콘 180×180(하트 로고) | ✅ |
| wrangler.toml | name = soonsu-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky · 흰 · 하트 + SOONSU WAXING · 네이버 예약) → 히어로(점무늬 · 기운 하트 로고 · h1 · 스티커 태그 3 · 버튼) → 체커 띠 + 흐르는 검은 띠 → #care(카드 3 · 번호 스티커) → #awards(검은 판 · 기운 상자 3) → #brazilian(가격 카드 2) → 체커 → #ba(폴라로이드 전후 6 · PC 3칸 / 모바일 옆 넘김) → #special(하트 카드 4 · 흑백 번갈아) → 체커 → #visit(정보 · 구글 지도 흑백) → 푸터(검정 · 반전 로고) → 모바일 하단 바(네이버 예약 검정 · 카톡 문의 · 전화)

## 토큰
paper #FAFAFA · ink #111111 · gray #555555 · 흰 #FFFFFF · 그림자 = 먹색 단색 오프셋 · 모서리 2px · 흑백만
