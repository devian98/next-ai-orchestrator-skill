# Next AI Orchestrator Skill Documentation

이 저장소는 **next-api-orchestrator** 스킬의 완전한 설계 문서를 포함합니다.

## 📚 문서 구조

- **[SKILL.md](./SKILL.md)** - 완전한 orchestrator 스킬 문서 (코드 재생산용)
- **[ANALYSIS.md](./ANALYSIS.md)** - 현재 코드 분석 및 개선 제안
- **[next-ai-project.zip](./next-ai-project.zip)** - 전체 프로젝트 소스

## 🎯 Purpose

Orchestrator 모듈은 비디오 생성 플랫폼의 **파이프라인 실행 엔진**입니다:

- 🎯 Pipeline Definition Management (YAML 기반)
- 🔄 Workflow Orchestration (Stage 간 데이터 전달)
- 📊 State Management (Task 상태 추적)
- 🚨 Error Recovery (재시도 및 에러 처리)
- 📝 Execution Logging (실행 이력 기록)

## 🏗️ Architecture

```
API Server (main-api.ts)          Worker (main-worker.ts)
      │                                  │
      ├─ HTTP Request                    ├─ SQS Polling
      ├─ Task Creation                   ├─ Pipeline Execution
      ├─ SQS Publish                     ├─ Task Update
      └─ < 100ms Response                └─ 1-5min Processing
      │                                  │
      └───────── SQS Queue ───────────────┘
```

## 🔑 Key Design Decisions

### 1. Service Separation
- **API Server**: 빠른 응답 (< 100ms)
- **Worker**: 긴 작업 처리 (1-5분)
- **SQS**: 비동기 통신

### 2. Message Flow
```
CreateVideoRequest (External)
    ↓ API Server
SqsTaskMessage (SQS)
    ↓ Worker
Pipeline Execution
```

### 3. 중요: taskId와 pipeline 생성 주체
- ❌ Worker가 생성하지 않음
- ✅ API Server가 생성하여 SQS에 발행
- Worker는 SQS 메시지에서 그대로 사용

## 📖 사용 방법

1. **SKILL.md** 읽고 전체 설계 이해
2. **ANALYSIS.md** 읽고 현재 코드와의 차이점 확인  
3. 필요시 코드 재생산

## 🔗 Related Documentation

- [Protocol.md](https://github.com/your-org/next-ai/docs/02-contracts/Protocol.md) - SQS 메시지 형식
- [Task Registry SKILL](https://github.com/your-org/next-ai/skills/core/next-api-task-registry/SKILL.md)
- [Stage Registry SKILL](https://github.com/your-org/next-ai/skills/core/next-api-stage-registry/SKILL.md)

---

**Version**: 2.0.0  
**Last Updated**: 2025-11-27  
**Author**: AI Documentation System
