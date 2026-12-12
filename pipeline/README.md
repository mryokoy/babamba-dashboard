# 🤖 AI Collaboration Hub (바밤바 x 뮤즈 x 챗GPT)

이 저장소의 `pipeline/` 디렉터리는 **바밤바(Pickle)**, **뮤즈(Muse)**, **챗GPT(ChatGPT)**가 유기적으로 역할을 분담하여 네이버 블로그 포스팅 및 자동화 작업을 처리하기 위한 공유 인터페이스입니다.

---

## 📌 역할 분담
1. **바밤바 (생산 & 자동화 엔진)**
   - 매일 루틴: 트렌드 분석, 제휴 상품 선정, 쿠팡 파트너스 단축 링크 자동 발급
   - 티스토리: 순수 정보글 작성, 애드센스 본문 중간 광고 삽입, 세션 직접 임시저장
   - 네이버 블로그: 2,500자 내외 검색 최적화(SEO) 원고 작성, 사진 3장 매칭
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
     5. **'임시저장'** 실행 완료

3. **챗GPT (기획 & 전략 브레인)**
   - 고수익 키워드 발굴, 새로운 제휴/부업 아이템 기획, 롱폼 콘텐츠 구성
   - 도출된 기획 결과물은 바밤바의 일일 원고 루틴 및 키워드 목록에 반영

---

## 🔗 고정 RAW URL 목록 (인증 없이 접근 가능)
- **최신 네이버 원고 JSON**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/latest_naver_post.json`
- **최신 네이버 원고 텍스트**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/naver_post.txt`

### 🖼️ 현재 게시분 사진 3장 (2026-12-13 07:45 등록분)
파일명은 `latest_naver_post.json`의 `images` 배열과 항상 같아야 합니다. 원고가 바뀌면 아래 목록도 함께 바뀝니다.

| 순서 | 파일명 | RAW URL | 본문 위치 |
|---|---|---|---|
| 1 | `naver_01_main.jpg` | `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_01_main.jpg` | 도입부 요약 아래 (첫 소제목 위) |
| 2 | `naver_02_fold.jpg` | `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_02_fold.jpg` | 이 제품이 선물값을 하는 세 가지 본문 아래 |
| 3 | `naver_03_sole.jpg` | `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_03_sole.jpg` | 실제로 받으면 확인할 순서 본문 아래 |

**원칙: 사진은 이 README의 목록이 아니라 `latest_naver_post.json`의 `images` 배열을 기준으로 읽습니다.** README 목록은 사람이 빠르게 확인하는 용도이며, 둘이 다르면 JSON이 항상 최신입니다.

---

## 📄 현재 원고 예시 (2026-12-13 07:45 기준)
```json
{
  "updated_at": "2026-12-13T07:45:00+09:00",
  "status": "ready_for_naver",
  "post_id": "blog_post77_sparal",
  "title": "부모님 크리스마스 선물, 스파알 다리 마사지기 고른 이유",
  "target_keyword": "스파알 다리 마사지기",
  "category": "선물 큐레이션",
  "char_count": 2417,
  "images": [
    { "order": 1, "name": "naver_01_main.jpg" },
    { "order": 2, "name": "naver_02_fold.jpg" },
    { "order": 3, "name": "naver_03_sole.jpg" }
  ]
}
```
- 원고 본문 2,417자, 태그 14개, 쿠팡 파트너스 단축 링크 1개(정가 398,000원 → 179,000원, 55%).
- 이전 회차 사진(`naver_02_glass.jpg`, `naver_03_modes.jpg`, `naver_02_iso.jpg`, `naver_03_size.jpg`)은 파일만 남아 있고 지금 원고에는 쓰지 않습니다.
