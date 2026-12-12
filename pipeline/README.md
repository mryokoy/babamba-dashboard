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
     3. 이미지 3장 다운로드 후 본문 해당 위치에 삽입
     4. 태그 (`tags`) 등록
     5. **'임시저장'** 실행 완료

3. **챗GPT (기획 & 전략 브레인)**
   - 고수익 키워드 발굴, 새로운 제휴/부업 아이템 기획, 롱폼 콘텐츠 구성
   - 도출된 기획 결과물은 바밤바의 일일 원고 루틴 및 키워드 목록에 반영

---

## 🔗 고정 RAW URL 목록 (인증 없이 접근 가능)
- **최신 네이버 원고 JSON**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/latest_naver_post.json`
- **최신 네이버 원고 텍스트**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/naver_post.txt`
- **대표 이미지 1**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_01_main.jpg`
- **대표 이미지 2**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_02_iso.jpg`
- **대표 이미지 3**: `https://raw.githubusercontent.com/mryokoy/babamba-dashboard/main/pipeline/images/naver_03_size.jpg`
