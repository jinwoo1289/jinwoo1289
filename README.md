## 박진우 | Backend Developer

Java · Spring Boot 백엔드 개발자입니다.
LLM은 추출에만 쓰고 판정은 코드로 두어, **같은 입력에 같은 결과와 근거**가 나오는 서비스를 만듭니다.

### 대표 프로젝트

**[JobFit](https://github.com/jinwoo1289/JobFit)** · [배포](https://jobfit-kjih.onrender.com)
채용공고 요건을 LLM으로 구조화하고, 규칙 기반으로 적합도와 판단 근거를 계산하는 추천 서비스
- 요건 추출 정답셋(31건)으로 정확도 측정 → 후처리 개선으로 F1 0.884 → 0.925
- 추출 결과 캐싱으로 재평가 시 LLM 호출 24회 → 4회, 응답 52.6초 → 33.4초
- LLM 장애 시 fallback 오분류(null vs OTHER) 버그 추적·수정

**[KakaoMCP-py](https://github.com/jinwoo1289/KakaoMCP-py)** · [Java 원본](https://github.com/jinwoo1289/KakaoMCP)
서울 지하철 실시간 도착 정보로 출발 시점을 판단하는 MCP 서버 (카카오 PlayMCP 공모전 출품)
- 외부 API 실패를 그럴듯한 값으로 덮지 않고 명시적 오류로 반환
- GitHub Actions CI로 린트·타입 검사(mypy strict)·테스트 자동화

**[HopeTail-BE](https://github.com/jinwoo1289/HopeTail-BE)** · 6인 팀 프로젝트
유기견 입양 플랫폼에서 JWT 인증/인가 담당 — Refresh Token 재발급, Redis 기반 로그아웃 토큰 블랙리스트

### Tech
Java · Spring Boot · Spring Security · JPA · PostgreSQL · MySQL · Redis · Docker

### Contact
📧 jinwoo2202@gmail.com