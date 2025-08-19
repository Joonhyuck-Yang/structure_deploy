# 🚀 GreenSteel 팀 개발 가이드

## 📋 **프로젝트 개요**

GreenSteel은 ESG 관리 플랫폼으로, DDD(Domain-Driven Design) 아키텍처를 기반으로 한 마이크로서비스 구조를 가지고 있습니다.

## 🏗️ **프로젝트 구조**

```
greensteel/
├── frontend/          # Next.js + TypeScript + Tailwind CSS
├── gateway/           # API Gateway (Python FastAPI)
├── service/           # 마이크로서비스들
│   ├── auth_service/  # 인증 서비스
│   ├── cbam/         # Carbon Border Adjustment Mechanism
│   ├── datagather/   # 데이터 수집 서비스
│   └── lci/          # Life Cycle Inventory
└── docs/             # 프로젝트 문서
```

## 🛠️ **개발 환경 설정**

### **1. 프론트엔드 설정**

```bash
cd frontend
pnpm install
cp env.example .env.local
# .env.local 파일에서 환경 변수 설정
pnpm dev
```

### **2. 백엔드 서비스 설정**

```bash
# 각 서비스별로 가상환경 생성 및 의존성 설치
cd service/[service-name]
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### **3. 환경 변수 설정**

각 서비스의 `.env` 파일을 `.env.example`을 참고하여 설정하세요.

## 🔄 **Git 워크플로우**

### **브랜치 전략**

- `main`: 프로덕션 브랜치
- `develop`: 개발 통합 브랜치
- `feature/*`: 기능 개발 브랜치
- `hotfix/*`: 긴급 수정 브랜치

### **커밋 메시지 규칙**

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅
refactor: 코드 리팩토링
test: 테스트 추가/수정
chore: 빌드 프로세스 또는 보조 도구 변경
```

## 🚀 **배포**

### **프론트엔드**
- Vercel을 통한 자동 배포
- `main` 브랜치에 푸시 시 자동 배포

### **백엔드**
- Railway를 통한 배포
- Docker 컨테이너 기반

## 📚 **주요 기술 스택**

- **프론트엔드**: Next.js, React, TypeScript, Tailwind CSS
- **백엔드**: Python, FastAPI, SQLAlchemy
- **데이터베이스**: PostgreSQL
- **인프라**: Docker, Railway, Vercel

## 🤝 **팀 협업 가이드**

1. **코드 리뷰**: 모든 PR은 최소 1명의 리뷰어 승인 필요
2. **테스트**: 새로운 기능 추가 시 테스트 코드 작성
3. **문서화**: API 변경 시 문서 업데이트
4. **커뮤니케이션**: Slack/Teams를 통한 실시간 소통

## 📞 **문의사항**

프로젝트 관련 문의사항이 있으시면 팀 리더에게 연락하세요.

---

**마지막 업데이트**: 2025년 8월 19일
**버전**: 1.0.0
