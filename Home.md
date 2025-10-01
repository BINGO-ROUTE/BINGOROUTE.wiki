
[[Frontend](https://www.notion.so/26998ccf34cf80a2add4fcd89b844970?pvs=21)](https://www.notion.so/26998ccf34cf80a2add4fcd89b844970?pvs=21)

[[Backend](https://www.notion.so/26998ccf34cf80d7ad51f8dca44bff5f?pvs=21)](https://www.notion.so/26998ccf34cf80d7ad51f8dca44bff5f?pvs=21)

[[Developement Tool](https://www.notion.so/26998ccf34cf80e6ae80dd688de83ce7?pvs=21)](https://www.notion.so/26998ccf34cf80e6ae80dd688de83ce7?pvs=21)

1. Frontend
    - **React**: 사용자 UI 구현
    - **React Router**: 페이지 라우팅
    - **Axios / Fetch API**: Django REST API 호출
    - **지도 API**:
        - Kakao Map API, Naver Map API, Google Maps API 중 선택
    - **Geolocation API** : 사용자의 GPS 좌표 획득
    - ⭐**상태 관리**: React Query (추천 결과/로그인 상태 관리)
    
    = ⭐⭐ 협의 필요한 사항 웹을 핸드폰에서 열었을 때도 화면 싱크에 맞게 구현해줄건지
    
    (React Native 사용)
    
2. Backend
    - **Django**: 서버/관리자 페이지/회원 관리
    - **Django REST Framework(DRF)**: REST API 제공
    - **Django ORM**: MySQL과 연동
    - **JWT**: 회원가입·로그인 인증

1. Database
    1. 수집 관련 테이블 
        - **이벤트 로그 테이블**: 클릭, 방문 기록이 남는 테이블
        - **회원 테이블**: 나이, 성별, 관심사(버튼 선택을 통해 본인이 가고싶은 관광지 분야별 선택)
        - **빙고/스탬프 테이블**: 유저별 방문 관광지 기록 및 빙고 완성 여부
    2. 페이지 관련 테이블
        - **관광지 테이블**: 관광지 ID, 이름, 위치(latitude/longitude), 카테고리, 설명 등
    3. 모델 관련 테이블 
        - **추천 로그**: 어떤 알고리즘으로 어떤 관광지 추천했는지

1. AI 추천 알고리즘
    - 추천 에이전트 구축화 or 모델 3개 생성

1. 배포(AWS)
    - **AWS** : Django(EC2 OR ECS) + React(Cloud Front) 서버
    - **AWS RDS (Postgree, Nosql=DynamoDB)**: DB 호스팅
    - **AWS S3**: 이미지/관광지 데이터 저장 (선택)
    - **Nginx + Gunicorn**: Django 배포
    - **Docker**: 컨테이너화 (개발/운영 환경 통일)
    
2. 유지보수
    - 사용자 의견 반영