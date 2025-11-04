# AI기반 구인구직 및 취업 준비 통합 플랫폼 프로젝트 Wiki

## 프로젝트 개요
- **개발 기간**: 15일
- **팀 구성**: 백엔드 2명, 프론트엔드 3명
- **기술 스택**: FastAPI, langchain, Docker, asyncio, SQLAlchemy DB: PostgreSQL, alembic, [Pinecone, Weaviate, 또는 pgvector(PostgreSQL 확장)], Redis(세션 확장)


- **목표**: AI기반 구인구직 및 취업 준비 통합 플랫폼

##  핵심 기능
1. 사용자 인증 (간편로그인, JWT 토큰), 블랙리스트 회원 관리
2. AI 기반 공고 분석 및 스터디 추천
3. AI 이력서/자기소개서 첨삭 및 매칭
4. AI 기반 포지션 및 기업 매칭
5. AI 모의 면접 및 피드백
6. AI 멘토링 및 Q&A


##  개발 일정

| 일차 | 작업 |
|------|------|
| 1-2 | 1일차 WBS 작성, 요구/UI/아키텍처 설계, 2일차 시스템 아키텍처, 프로세스, DB, 화면설계도 |
| 3-4 | 인프라 및 개발환경 구축 (백엔드), 레포/브랜치 CI 파이프라인 구축, 서버 인프라 및 배포 구축, 인증/보안기반(OAuth/세션)구현 |
| 5-6 | 기능 개발, 회원 페이지, 사용자 로그인 기능, 마이페이지, 관리자 페이지, 권한별 메뉴 표시 |
| 7-8 | 기업 채용공고, 기업별 채용공고 리스트, 기업별 채용공고 등록/수정, 기업별 채용공고 상세 |
| 9-10 | 이력서/자소서, 이력서/자소서 업로드, 이력서/자소서 AI 첨삭, 기업 공고별 이력서/자소서 AI 첨삭, 기업 공고별 첨삭된 이력서 검색 기능 |
| 11 | 공고별 스터디 항목 추천 AI, 기업공고 분석, 스터디 항목 추천 및 로드맵 제공 |
| 12 | 모의면접 AI(텍스트), 기업공고 분석, 면접 시나리오 및 질문 AI 설계, 면접 응답 분석/피드백 |
| 13 | 테스트 및 발표준비, 테스트 및 결함수정, 마지막 발표준비 |



## 배포

### Dockerfile
```
FROM python:3.13

WORKDIR /app



RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    libpq-dev \
    libjpeg-dev \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### docker-compose.yml
```yaml
version: '3.8'
services:
  backend:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
    environment:
      - DATABASE_URL=postgresql://user:password@localhost:5432/job_platform
      - REDIS_URL=redis://localhost:6379/0
      - JWT_SECRET=${JWT_SECRET}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    restart: unless-stopped
```

## AWS Lightsail 배포

### 1. 인스턴스 준비
```bash
# 시스템 업데이트 및 Docker 설치
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose -y

# Docker 권한 설정
sudo usermod -aG docker $USER
```

### 2. 프로젝트 배포
```bash
# 저장소 클론
git clone https://github.com/your-username/your-repo.git
cd your-repo/BACKEND

# 환경 변수 설정
nano .env.
nano .env.production
```

### 3. 환경 변수 예시

#### .env.example
```
ENVIRONMENT=
PORT=
HOST=

DOMAIN=
EMAIL=

DATABASE_URL=
DB_PASSWORD=
DB_NAME=
DB_USER=
DB_HOST=

REDIS_HOST=
REDIS_PORT=

JWT_SECRET=
JWT_ALGORITHUM=
ACCESS_TOKEN_EXPIRE_MINUTES=

OPENAI_API_KEY=


AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BUCKET_NAME=
AWS_ENDPOINT_URL=
```

### 4. 서비스 실행
```bash
# Docker Compose로 실행
sudo docker-compose up -d

# 로그 확인
sudo docker-compose logs -f
```

### 5. 방화벽 설정
Lightsail 콘솔에서 다음 포트를 개방:
- HTTP: 80
- HTTPS: 443
- Custom: 8000 (API 서버)

## 환경변수 (.env.example)

```
ENVIRONMENT=
PORT=
HOST=

DOMAIN=
EMAIL=

DATABASE_URL=
DB_PASSWORD=
DB_NAME=
DB_USER=
DB_HOST=

REDIS_HOST=
REDIS_PORT=

JWT_SECRET=
JWT_ALGORITHUM=
ACCESS_TOKEN_EXPIRE_MINUTES=

OPENAI_API_KEY=


AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BUCKET_NAME=
AWS_ENDPOINT_URL=
```

## 프로젝트 구조

```
BACKEND/
├── alembic/
│   ├── __pycache__/
│   ├── versions/
│   ├── env.py
│   ├── README
│   └── script.py.mako
├── app/
│   ├── __pycache__/
│   ├── config/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── development.py
│   │   ├── production.py
│   │   └── settings.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── applications.py
│   │   ├── auth.py
│   │   ├── interview.py
│   │   ├── job_postings.py
│   │   ├── resumes.py
│   │   ├── study_guide.py
│   │   └── users.py
│   ├── __init__.py
│   ├── ai.py
│   ├── database.py
│   ├── models.py
│   ├── redis_client.py
│   ├── scheduler.py
│   ├── schemas.py
│   └── security.py
├── certbot/
│   ├── conf/
│   ├── www/
|── nginx_config
│└── nginx.conf
├── venv/
├── .env
├── .env.example
├── .gitignore
├── alembic.ini
├── docker-compose.dev.yml
├── docker-compose.yml
├── Dockerfile
├── main.py
├── README.md
└── requirements.txt
```

## 주의사항

- JWT Refresh Token 미구현 (Access Token 24시간)
- SQLite 동시성 제한 (트래픽 적어 문제없음)
- OpenAI API 비용 모니터링 (월 $10 이하 목표)
- 대댓글은 1depth만 지원
- Rate Limiting 미구현