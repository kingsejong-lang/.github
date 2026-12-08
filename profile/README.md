<div align="center">

# KingSejong

**한글 문법으로 프로그래밍하는 언어 (v0.9.1)**

`배열을 걸러낸다(...)` 처럼 조사로 메서드를 잇는 인터프리터 언어이자, 마크다운 문서의 한국어 절차문을 결정적 코드로 컴파일해 실행하는 워크플로우 엔진입니다. 받침에 따라 `을/를` 처럼 달라지는 조사를 모두 알아듣습니다.

*A programming language with Korean grammar: particle-based method chaining, a controlled Korean procedural workflow compiler (`.md` → `.ksj`), a tree-walking evaluator and a bytecode VM, written in C++23.*

[플레이그라운드](https://kingsejong-lang.github.io/kingsejong-lang/) ·
[문서](https://kingsejong-lang.github.io/kingsejong-lang/docs/) ·
[API 레퍼런스](https://kingsejong-lang.github.io/kingsejong-lang/api/) ·
[릴리스 (v0.9.1)](https://github.com/kingsejong-lang/kingsejong-lang/releases/tag/v0.9.1) ·
[토론](https://github.com/kingsejong-lang/kingsejong-lang/discussions)

</div>

---

## 맛보기

### KingSejong 코드 (`.ksj`)

```ksj
# 1. 조사 기반 메서드 체이닝
점수들 = [65, 92, 78, 88, 95, 71]
우수_점수 = 점수들을 걸러낸다(함수(x) { 반환 x >= 80 })
출력("우수 점수:", 우수_점수)

# 2. 요소 반복과 문자열 보간
함수 인사(이름) {
    반환 "안녕하세요, ${이름}님!"
}
["세종", "장영실"] 각각에 대해 이름으로 {
    출력(인사(이름))
}
```

```
우수 점수: [92, 88, 95]
안녕하세요, 세종님!
안녕하세요, 장영실님!
```

### 한국어 절차문 워크플로우 (`.md`, v0.9.0)

```markdown
# 주문 승인 절차

이 설명 문장은 절차 게이트 밖의 일반 산문이므로 실행되지 않습니다.

## 절차
- 주문금액은 150000이다.
- 주문금액이 100000 이상이면 "무료 배송"을 출력한다.
```

```
무료 배송
```

두 예제 모두 설치 없이 [웹 플레이그라운드](https://kingsejong-lang.github.io/kingsejong-lang/)에서 평가기(AST) 또는 바이트코드 VM으로 바로 실행하고, 워크플로우 변환 미리보기와 오타 교정까지 체험해 볼 수 있습니다.

## 저장소

| 저장소 | 설명 |
|---|---|
| [kingsejong-lang](https://github.com/kingsejong-lang/kingsejong-lang) | 언어 본체 (`v0.9.1`): 렉서·파서·평가기·바이트코드 VM, 한국어 절차문 워크플로우 컴파일러(`kingsejong workflow`), 표준 라이브러리, LSP 서버, 린터·포매터, VS Code 확장, WASM 웹 플레이그라운드 |
| [kingsejong-examples](https://github.com/kingsejong-lang/kingsejong-examples) | 기초부터 실습 프로젝트까지 예제로 배우는 KingSejong 레슨 모음 |
| [playground-frontend](https://github.com/kingsejong-lang/playground-frontend) | 여러 언어를 실행하는 멀티 언어 웹 코드 플레이그라운드 프런트엔드 (Next.js) |
| [playground-backend](https://github.com/kingsejong-lang/playground-backend) | 샌드박스 컨테이너 기반 코드 실행 백엔드 및 KingSejong 런타임 이미지 |
| [playground-proto](https://github.com/kingsejong-lang/playground-proto) | 플레이그라운드 서비스 간 gRPC/Protobuf API 정의 |

## 참여하기

- **질문과 아이디어**: [Discussions](https://github.com/kingsejong-lang/kingsejong-lang/discussions)
- **버그와 기능 제안**: [Issues](https://github.com/kingsejong-lang/kingsejong-lang/issues/new/choose)
- **코드 기여**: [기여 가이드](https://github.com/kingsejong-lang/kingsejong-lang/blob/main/docs/CONTRIBUTING.md)를 먼저 읽어 주세요
- **보안 취약점**: 공개 이슈 대신 [보안 정책](https://github.com/kingsejong-lang/.github/blob/main/SECURITY.md)에 따라 비공개로 알려 주세요
