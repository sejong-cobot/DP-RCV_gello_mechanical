# H2017_gello_mechanical

<div align="center">
<img src="./images/h2017_gello.png" alt="H2017 GELLO 기구부 모델" width="400">
</div>

H2017 로봇을 원격 조작하기 위한 GELLO 기구부 모델입니다. URDF와 링크별 STL 메쉬를 포함합니다.

> 미완성 (Work in Progress)
> 현재 설계가 완료되지 않은 상태이며, 아래 항목들을 반영해 계속 업데이트할 예정입니다.

## 구성

```
H2017_gello_mechanical/
├── description/
│   └── H2017_gello_description.urdf   # 6축 URDF
└── mesh/
    ├── base.stl
    ├── link1_shoulder.stl
    ├── link2_upper_arm.stl
    ├── link3_elbow.stl
    ├── link4_forearm.stl
    ├── link5_wrist.stl
    └── link6_handle.stl
```

## 현재 상태 및 업데이트 예정

아직 고려해야 할 설계 요소가 많이 남아 있습니다.

- **모터 선 연결**: 모터 간 배선 경로와 케이블 정리 공간이 아직 설계에 반영되지 않았습니다.
- **그리퍼 선정에 따른 손잡이 설계**: 진공 그리퍼 사용에 적합하도록 손잡이를 설계할 에정입니다.
- **그 외 설계 요소**: 조립성, 부품 간 간섭 등 추가 검토 후 수정될 수 있습니다.

따라서 현재 버전의 형상과 URDF 값(관절 제한 등)은 이후 변경될 수 있습니다.
