# 🤖 AI Collaboration Hub (바밤바 x 뮤즈 x 챗GPT)

이 저장소의 `pipeline/` 디렉터리는 **바밤바(Pickle)**, **뮤즈(Muse)**, **챗GPT(ChatGPT)**가 유기적으로 역할을 분담하여 네이버 블로그 포스팅 및 자동화 작업을 처리하기 위한 공유 인터페이스입니다.

---

## 📌 역할 분담 (2026-12-13 최신화)
1. **바밤바 (생산 & 자동화 엔진)**
   - 매일 루틴: 트렌드 분석, 제휴 상품 선정, 원고 작성 및 쿠팡/올리브영/토스 제휴 링크 연결
   - 티스토리: 롱테일 순수 정보글 70%+ 유지(중복 주제 사전 차단), 애드센스 본문 중간 광고 삽입(글당 1곳), 세션 직접 임시저장
   - 네이버 블로그: 2,500자 내외 검색 최적화(SEO) 원고 작성, 사진 3장 매칭 (애드포스트 심사를 위해 영유아·광고성 편중 없이 살림·가전·일상 정보글 비중 유지)
   - 산출물 푸시: 매일 원고 생성 시 `pipeline/`에 최신 원고(`naver_post.txt`)와 메타정보(`latest_naver_post.json`), 사진(`images/`)을 커밋 & 푸시

2. **뮤즈 (아이폰 사파리 네이버 실행 엔진)**
   - 아래 고정 URL에서 최신 메타정보와 원고를 읽어옵니다:
     - 메타정보: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/latest_naver_post.json`
     - 원고 본문: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/naver_post.txt`
   - 아이폰 사파리를 통해 네이버 블로그 스마트에디터에 접속하여:
     1. 제목 (`title`) 입력
     2. 본문 텍스트 복사 및 붙여넣기
     3. 사진 3장 다운로드 후, `latest_naver_post.json`의 `images[].position` 지시 위치에 삽입
     4. 태그 (`tags`) 등록
     5. **제휴 링크 확인 및 다양화(중요)**: 원격 환경에서 네이버 로그인이 차단되어 바밤바가 `naver.me`를 직접 발급하지 못할 때가 있습니다. `offer.naver_connect_preferred`가 `true`인 경우, 뮤즈가 사파리에서 **네이버 쇼핑 커넥트(`https://brandconnect.naver.com/1018361254596512/affiliate/products`)**에 접속해 동일/대체 상품의 `naver.me` 단축 링크를 발급할 수 있으면 본문 링크와 공정위 문구를 쇼핑 커넥트로 교체해 주세요(발급 불가 시 기존 링크 유지).
     6. **'임시저장'** 실행 완료
   - 네이버 이웃 소통·서로이웃 신청 병행: 애드포스트 승인(지난달 UV/PV 종합 심사)과 검색 유입 확보를 위해 일 방문자 100명+ 달성을 목표로 꾸준히 진행

3. **챗GPT (출석·체험단·스레드 소통 전담)**
   - 매일 출석체크(09:00), 체험단 응모(10:15)·당첨 확인(17:00), 스레드 피드 소통(12:30·21:55), 알라딘 월요일 램프데이(10:10) 담당

---

## 💡 4채널 제휴 링크 & 수익화 공통 기준 (2026-12-13)
- **왜 최근 쿠팡 링크가 많았나**: 원격 브라우저에서는 네이버 로그인 차단(쇼핑 커넥트 불가), 올리브영 '업데이트된 가이드 동의' 대기, 토스 API 유동 IP 차단으로 쿠팡 세션만 열려 있었기 때문입니다.
- **앞으로의 4채널 운영 원칙**:
  - **네이버 블로그**: 타사 외부 링크 편중을 피하기 위해 **네이버 쇼핑 커넥트(`naver.me`)**를 1순위로 우선 적용(뮤즈 사파리 발급 또는 건직님 제공분)하고, 올리브영(`oy.run`)·토스(`toss.shopping`)·쿠팡(`link.coupang.com`)을 상품 강점에 맞게 교차 배치합니다.
  - **티스토리**: 외부 링크에 관대하므로 쿠팡·토스·올리브영·네이버를 고루 쓰되, **애드센스 검토 단계**에서는 사이트 삭제·재등록을 금지하고 매일 롱테일 정보글 발행 및 구글 서치콘솔 색인 요청을 유지합니다(티스토리 금지 광고인 **앵커·오퍼월 광고 OFF** 필수).

---

## 🔗 고정 RAW URL 목록 (인증 없이 접근 가능)
- **최신 네이버 원고 JSON**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/latest_naver_post.json`
- **최신 네이버 원고 텍스트**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/naver_post.txt`

### 📌 별도 인계 원고 — 툴디 서포터즈 15기 홍보글 (2026-12-25, 일회성)
정규 슬롯 원고(`naver_post.txt`·`latest_naver_post.json`)와 별개로, 툴디 서포터즈 15기 지원 가산점 항목②용 네이버 블로그 홍보글입니다. **임시저장까지만**(발행 금지).
- 안내·원고 전문: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/tooldi_15_promo_naver.md`
- 복붙용 본문: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/tooldi_15_promo_naver_plain.txt`
- 메타 JSON: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/tooldi_15_promo_naver.json`

### 🖼️ 현재 게시분 사진 3장 (2026-12-20 07:35 등록분 · 필립스 i9000 프레스티지 XP9205/30)
파일명은 `latest_naver_post.json`의 `images` 배열과 항상 같아야 합니다. 원고가 바뀌면 아래 목록도 함께 바뀝니다.

| 순서 | 파일명 | RAW URL | 본문 위치 |
|---|---|---|---|
| 1 | `naver_01_main.jpg` | `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_01_main.jpg` | 1차 CTA(👉 링크) 아래 · '■ 굵어진 수염도 한 번에 넘기는 700만 컷' 위 — [사진1] |
| 2 | `naver_02_head.jpg` | `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_02_head.jpg` | '■ 굵어진 수염도 한 번에 넘기는 700만 컷' 아래 · '■ 압력 센서가 "너무 세게 밀지 마세요"라고 알려줍니다' 위 — [사진2] |
| 3 | `naver_03_station.jpg` | `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_03_station.jpg` | '■ 아쉬운 점' 아래 · '■ 같은 가격대에서 비교한다면' 위 — [사진3] |

**원칙: 사진은 이 README의 목록이 아니라 `latest_naver_post.json`의 `images` 배열을 기준으로 읽습니다.** README 목록은 사람이 빠르게 확인하는 용도이며, 둘이 다르면 JSON이 항상 최신입니다.

---

## 📄 현재 원고 예시 (2026-12-13 07:45 기준)
```json
{
  "updated_at": "2026-12-13T19:40:00+09:00",
  "status": "ready_for_naver",
  "post_id": "blog_post79_carvac",
  "title": "차량용 청소기 21000Pa, 아기 카시트 부스러기 3분에 끝",
  "target_keyword": "차량용 청소기",
  "category": "신박한 발견템",
  "char_count": 2974,
  "images": [
    { "order": 1, "name": "naver_01_main.jpg" },
    { "order": 2, "name": "naver_02_pour.jpg" },
    { "order": 3, "name": "naver_03_sofa.jpg" }
  ]
}
```
- 원고 본문 2,974자(공백 포함), 태그 14개, 쿠팡 파트너스 단축 링크 1개(98,900원, 벤딕트 실버라이닝 퓨어 PRO 필터 패키지 세트 VDT-V20B).
- 이전 회차 사진(`naver_02_fold.jpg`, `naver_03_sole.jpg`, `naver_02_glass.jpg`, `naver_03_modes.jpg`, `naver_02_iso.jpg`, `naver_03_size.jpg`, `naver_02_agesmart.jpg`, `naver_03_case.jpg`)은 지금 원고에는 쓰지 않습니다.
- 최신 회차(2026-12-20 아침): 필립스 i9000 프레스티지 XP9205/30 제휴 리뷰 4,384자(아빠 그루밍, 쇼핑커넥트 전용) · 사진 3장 `naver_01_main.jpg`(구성 공식 컷)·`naver_02_head.jpg`(헤드 클로즈업)·`naver_03_station.jpg`(세척 거치대).
