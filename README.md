# Abyss Defense

모바일(Android) 대상의 2.5D 로그라이크 웨이브 디펜스 게임 프로젝트입니다.  
Unity 2022.3 LTS + URP 기반으로, 데이터 주도(ScriptableObject) 아키텍처를 목표로 합니다.

## 프로젝트 정보
- 프로젝트명: `Abyss Defense`
- 엔진: `Unity 2022.3.62f3` (LTS)
- 렌더링: `URP 14.0.12`
- 타겟 플랫폼: `Android`
- IDE: `JetBrains Rider`

## 저장소 구조
이 저장소는 **루트와 Unity 프로젝트 루트가 다릅니다**.

- 저장소 루트: `C:\my\Abyss-Defense`
- Unity 프로젝트 루트: `C:\my\Abyss-Defense\AbyssDefense`

## 실행 방법
1. Unity Hub 실행
2. `Add project from disk` 선택
3. `C:\my\Abyss-Defense\AbyssDefense` 폴더 선택
4. Unity `2022.3.62f3`로 열기

## 아키텍처 원칙
- 데이터 주도 설계: 밸런스/웨이브/유닛/업그레이드 데이터는 ScriptableObject로 분리
- 관심사 분리: 전투/스폰/UI/업그레이드 로직 분리, 거대 스크립트 금지
- 조합 우선: 상속보다 컴포넌트 조합 우선
- 테스트 가능성: 순수 로직 서비스는 EditMode 테스트 가능한 구조로 설계
- 싱글톤 남용 금지: Bootstrap(Composition Root) + 인터페이스 주입 기반

## 권장 런타임 폴더(초기안)
아래 구조를 기준으로 점진적으로 확장합니다.

```text
Assets/
  _Project/
    AbyssDefense/
      Runtime/
        Core/
        Gameplay/
        UI/
        Infrastructure/
      DataAssets/
      Scenes/
      Editor/
      Tests/
      Assemblies/
```

## Git 규칙
- Unity 생성 산출물(`Library`, `Temp`, `Logs`, `UserSettings`, `*.csproj`, `*.sln`)은 `.gitignore`로 제외
- 커밋 대상: `Assets`, `Packages`, `ProjectSettings`
- IDE는 Rider 사용 기준으로 사용자 설정 파일(`*.DotSettings.user`, `*.sln.iml`) 제외

## 코딩 컨벤션
- 루트의 `AGENTS.md`에 정의된 Unity 클라이언트 컨벤션 준수
- 섹션 헤더, 네이밍, 이벤트/프로퍼티 노출 방식, MonoBehaviour 규칙을 표준으로 사용

## 다음 권장 작업
1. 템플릿 샘플(`SampleScene`) 유지/삭제 정책 확정
2. `_Project/AbyssDefense` 런타임 폴더 및 asmdef 경계 생성
3. Bootstrap 씬/엔트리 포인트 구성
4. Wave/Unit/Upgrade ScriptableObject 스키마부터 정의
