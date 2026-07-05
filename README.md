# vpn-route-bin

`vpn-route`의 사전 빌드 바이너리를 배포하기 위한 저장소입니다.

이 저장소는 의도적으로 작게 유지합니다. 소스 코드와 구현 문서는 메인 `vpn-route` 저장소에 두고, 이곳은 GitHub Releases, 체크섬, 플랫폼별 바이너리 다운로드 용도로 사용합니다.

## 의도한 구조

```text
.
├── README.md
└── releases/ 또는 GitHub Releases
```

## 릴리스 체크리스트

```mermaid
flowchart LR
  Build["vpn-route 빌드"] --> Sign["체크섬 생성"]
  Sign --> Upload["바이너리 업로드"]
  Upload --> Tag["릴리스 태그"]
  Tag --> Verify["다운로드 검증"]
```

## 메모

- 소스 변경은 `vpn-route`에 둡니다.
- 가능하면 바이너리는 GitHub Releases 첨부 파일로 배포합니다.
- 모든 바이너리에 SHA-256 체크섬을 함께 제공합니다.
- 로컬 장비 설정이나 VPN 프로필은 커밋하지 않습니다.
