# 변경 내역

## v2.6.0 (2026-12-06)

### Added

- 프리셋 에셋의 Avatars
    - Setup 메뉴 사용 시 아바타가 등록된 프리셋 자동 선택

## v2.5.3 (2026-11-04)

### Fixed

- Armature·Hips·UpperLeg 스케일을 축마다 다르게 변경한 아바타의 무릎 위치 오류
- Armature·Hips·UpperLeg 스케일의 한 축을 음수로 변경한 아바타의 무릎 위치 오류

## v2.5.2 (2026-11-04)

### Changed

- Armature·Hips·UpperLeg 이동·회전 시 무릎 깊이를 현재 무릎 위치 기준으로 적용

### Fixed

- Armature·Hips·UpperLeg 스케일을 변경한 아바타의 무릎 위치 오류

## v2.5.1 (2026-11-03)

### Fixed

- Outline Z Bias 적용 시 AAO Merge Material이 피부 머티리얼을 찾지 못하는 문제

## v2.5.0 (2026-11-02)

### Added

- 프리셋 에셋의 Outline Z Bias
    - 아바타 빌드 시 lilToon 피부 머티리얼에 한해 적용
    - 값이 설정된 프리셋
        - Karin

## v2.4.0 (2026-10-22)

### Changed

- NDMF 1.8.0 이상 필요
- 빌드 시 생성하는 오브젝트 이름
    - Knee.L → KneeFixer.Knee.L
    - Knee.L.001 → KneeFixer.Target.L

## v2.3.1 (2026-10-19)

### Fixed

- EditorOnly 오브젝트 또는 다른 아바타 아래에 있어 무시되는 Knee Fixer의 인스펙터 경고 누락
- 아바타 밖에 있는 Knee Fixer의 인스펙터 경고 누락
- Humanoid Animator가 없는 아바타 빌드 시 NDMF 콘솔 경고 누락

## v2.3.0 (2026-10-10)

### Added

- 다국어 지원(영어, 일본어, 한국어, 중국어 간체, 중국어 번체)

### Changed

- 제외된 다리 경고 표시 위치
    - Unity 콘솔 → NDMF 콘솔

## v2.2.1 (2026-10-10)

### Changed

- LowerLeg 본이 이미 Position·Parent Constraint(VRC, Unity)로 움직이는 다리는 제외하고 경고 표시
- 아바타 빌드 시 Modular Avatar 이후에 적용

### Fixed

- 표시 이름이 같은 프리셋이 목록에 하나만 표시되는 문제

## v2.2.0 (2026-10-02)

### Added

- 프리셋
    - Eku

### Changed

- Manuka 프리셋을 하위 메뉴로 구성

### Fixed

- None 프리셋 선택 시 무릎 깊이가 이전 값으로 돌아가는 문제
- 프로젝트 창에서 프리팹 에셋 선택 후 Setup 실행 시 오류

## v2.1.4 (2026-09-10)

### Fixed

- 프리셋 및 무릎 깊이의 Revert 기능 누락

## v2.1.3 (2026-09-07)

### Fixed

- VRChat Avatars SDK 3.10.0 미만 버전에서 컴파일 오류
- 프리셋에서 변경한 무릎 깊이가 인스펙터와 빌드에 반영되지 않는 문제
- 프리셋 추가·삭제 및 표시 이름 변경 시 인스펙터 목록 갱신 누락

## v2.1.2 (2026-08-27)

### Changed

- 프리셋 표시 이름
    - Manuka (マヌカ) → Manuka (マヌカ) - Style A
    - Manuka (マヌカ) v2 → Manuka (マヌカ) - Style B
- 라이선스
    - MIT → MIT-0

### Removed

- VRC Constraint 재사용 로직

### Fixed

- EditorOnly 태그가 지정된 오브젝트 및 하위 오브젝트의 Knee Fixer까지 포함하는 중복 판정 문제

## v2.1.1 (2026-08-25)

### Fixed

- 중복으로 적용되지 않는 Knee Fixer의 인스펙터 설정 잠금 누락

## v2.1.0 (2026-08-22)

### Added

- 프리셋
    - Manuka v2
- 인스펙터에서 여러 Knee Fixer 동시 설정
- Knee Fixer 중복 경고 및 해당 오브젝트 선택 버튼

### Changed

- VPM 패키지화
- 중복 Knee Fixer 중 아바타 루트에 가장 가까운 하나만 적용

## v2.0.2 (2026-07-23)

### Fixed

- 아바타 루트의 위치·회전·스케일에 따른 무릎 위치 오류
    - Modular Avatar의 Manual Bake
    - AvaPo!의 Clone

## v2.0.1 (2026-07-23)

### Added

- 프리셋
    - Milfy

### Changed

- 불러오기에 실패한 프리셋은 목록에서 제외하고 경고 표시

## v2.0.0 (2026-07-13)

### Added

- Setup 메뉴
- 커스텀 프리셋 에셋 및 생성 메뉴
- 인스펙터에 Knee Fixer 버전 표시

### Changed

- 자동 설정을 아바타 빌드 과정에서 적용
- 프리셋 저장 방식
    - 고정 목록 → 개별 에셋

### Removed

- Modular Avatar 의존성

## v1.4.0 (2026-05-05)

### Changed

- 일부 파일 이름 및 경로
- 인스펙터의 본 참조 항목 제목
    - Debug → Bone References

## v1.3.4 (2026-03-18)

### Added

- 프리셋
    - Ichigo
    - Riru

## v1.3.3 (2026-03-07)

### Added

- 프리셋
    - Manuka

### Changed

- 수동 설정 프리셋 이름
    - Custom → None
- 아바타 프리셋 이름에 일본어 이름을 함께 표시

### Removed

- 프리셋 프리팹

### Fixed

- AAO: Avatar Optimizer의 ‘알 수 없는 컴포넌트’ 경고 문제

## v1.3.2 (2026-02-01)

### Fixed

- VRChat Worlds SDK에서 컴파일 오류

## v1.3.1 (2026-01-31)

### Fixed

- VRChat Avatars SDK의 AutoFix 경고 문제

## v1.3.0 (2026-01-31)

### Added

- 자동 설정 기능

### Removed

- README

## v1.2.0 (2026-01-20)

### Added

- 프리셋 프리팹
    - Plum

## v1.1.0 (2025-12-26)

### Added

- 프리셋 프리팹
    - Rinasciita

## v1.0.1 (2025-12-25)

### Changed

- README

## v1.0.0 (2025-12-25)

### Added

- 최초 출시
