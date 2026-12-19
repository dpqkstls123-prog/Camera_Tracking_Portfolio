# 2축 카메라 트래킹 — 기구 설계 자료

채성주 · 2025 캡스톤디자인

Fusion 360에서 직접 모델링한 데이터를 STEP 형식으로 내보낸 자료입니다. Yaw축은 위성기어 설계·출력·조립 후 실제 자동 추적까지 구현했고, Pitch축은 설계 자료를 남겼습니다.

## 1. Yaw축 조립 모델

| Yaw축 프레임 | 위성기어 조립체 |
| --- | --- |
| <img src="frame.jpg" alt="Yaw축 프레임 조립체" width="420"> | <img src="planetary_assembly.jpg" alt="위성기어 조립체" width="420"> |
| [프레임 STEP](frame.step) · 모터 및 회전판을 포함한 하부 구조 | [위성기어 STEP](planetary_assembly.step) · 썬기어, 플래닛기어, 링기어 및 캐리어 |

위성기어 잇수는 썬기어:플래닛기어:링기어 = 16:32:80입니다. 링기어 고정, 썬기어 입력, 캐리어 출력 조건에서 감속비는 6:1입니다.

## 2. Yaw축 부품

| 형상 | 모델 및 역할 |
| --- | --- |
| <img src="ring_gear.jpg" width="160" alt="링기어"> | [링기어](ring_gear.step) · 고정 내접기어 |
| <img src="sun_gear.jpg" width="160" alt="썬기어"> | [썬기어](sun_gear.step) · 모터 입력측 기어 |
| <img src="planet_gear.jpg" width="160" alt="플래닛기어"> | [플래닛기어](planet_gear.step) · 썬기어와 링기어 사이에서 동력 전달 |
| <img src="carrier_upper.jpg" width="160" alt="캐리어 상단"> | [캐리어 상단](carrier_upper.step) · 플래닛기어 배치 구조 |
| <img src="carrier_lower.jpg" width="160" alt="캐리어 하단"> | [캐리어 하단](carrier_lower.step) · 플래닛기어 배치 구조 |
| <img src="motor_bracket.jpg" width="160" alt="모터 브래킷"> | [제작 브래킷](motor_bracket.step) · 모터 고정 구조 |
| <img src="disc.jpg" width="160" alt="원판"> | [원판](disc.step) · 회전판 형상 |
| <img src="upper_shaft.jpg" width="160" alt="상단 샤프트"> | [상단 샤프트](upper_shaft.step) |
| <img src="lower_shaft.jpg" width="160" alt="하단 샤프트"> | [하단 샤프트](lower_shaft.step) |
| <img src="shaft_extension.jpg" width="160" alt="회전축 연장"> | [회전축 연장](shaft_extension.step) |

## 3. Pitch축 설계

| 형상 | 모델 |
| --- | --- |
| <img src="pitch_support_left.jpg" width="220" alt="Pitch축 좌측 지지대"> | [Pitch축 좌측 지지대](pitch_support_left.step) |
| <img src="pitch_support_right.jpg" width="220" alt="Pitch축 우측 지지대"> | [Pitch축 우측 지지대](pitch_support_right.step) |
| <img src="pitch_camera_mount.jpg" width="220" alt="Pitch축 카메라 지지대"> | [Pitch축 카메라 지지대](pitch_camera_mount.step) |

Pitch축 지지 구조와 Astra RGB-D 카메라 장착부 설계 모델입니다. Pitch축 구동 및 2축 동시 추적 구현 결과를 의미하지는 않습니다.

## 4. 구동부 참조 형상

<img src="dc_motor.jpg" alt="DC 모터 참조 모델" width="240">

[DC 모터 STEP](dc_motor.step) — 상용 DC 모터의 배치 및 조립 검토를 위해 직접 모델링한 참조 형상입니다. 모터 자체의 전기·기계적 내부 설계를 의미하지는 않습니다.

## 파일 활용 및 검증 범위

- STEP 16개 모두 3D 형상 데이터로 열어 확인했습니다. 미리보기는 해당 STEP 형상에서 생성했습니다.
- STEP은 중립 CAD 형식이며, Fusion 360의 원본 파라메트릭 설계 이력이나 조인트·구동 설정을 포함하지 않습니다.
- 기구 설계 형상과 실물 제작·동작 검증의 범위는 구분됩니다. 60° 시험 기록 59.77°는 기구 조립 전 모터 단독 엔코더 측정값입니다.
- [저장소 개요](../README.md) · [시연 영상 및 개발 과정](https://dpqkstls123-prog.github.io/Camera_Tracking_Portfolio/)
