# 배포 안내

ColdGuard는 구역마다 배포 도구가 다릅니다. 앱 이미지는 모두 CI가 검사해 ECR에 올린 같은 이미지를 씁니다.

| 대상 | 도구 | 설정 위치 |
| --- | --- | --- |
| 중앙 공용 인프라 (Mosquitto, MySQL, 백업, 지표·로그 수집, 네트워크 정책, 인그레스) | Argo CD | 이 저장소 `infra/aws/`, `argocd/` |
| 중앙 앱 (수집 워커, 통제 API) | Argo CD | 비공개 저장소 `coldguard-deploy` (CI가 이미지 값을 갱신) |
| 시설 앱 (수집기, 제어기, 현장 웹) | Ansible | `coldguard-iac`의 `ansible/` (릴리스 파일로 이미지 지정) |
| KT 관제 허브 (관제 스택, 통제 UI)와 kt-load 서버 | Ansible | `coldguard-iac`의 `ansible/` |
| AWS 리소스, Argo CD·Tailscale operator 첫 설치 | Terraform | `coldguard-iac`의 `terraform/`, `bootstrap/` |

- 앱 설정은 환경변수가 우선이고, 없으면 `common/coldguard_config.py` 기본값을 씁니다.
- 일반 설정은 ConfigMap, 인증 정보는 Secret으로 넣고 실제 값은 커밋하지 않습니다.
