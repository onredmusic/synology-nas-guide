# 시놀로지 NAS 실전 가이드

시놀로지 NAS를 "비싼 외장하드"가 아니라 **내 데이터의 운영체제**로 쓰기 위한 강좌의 예제·체크리스트 저장소입니다.
블로그 연재 **시놀로지 NAS 80회**와 회차 번호를 그대로 맞춰 두었습니다. 글에서 설명한 확인 항목과 계산을 여기서 바로 손에 잡히게 쓸 수 있습니다.

- 블로그 연재: <https://onredmusic.infinityfree.me/category/synology-nas/>
- 1회차 글: [시놀로지 NAS, 아직 '비싼 외장하드'로 쓰고 있나요? — Btrfs·SHR 첫 단추와 80회 로드맵](https://onredmusic.infinityfree.me/2026/12/10/synology-nas-01-dsm-btrfs-shr/)
- 대상: 폴더·권한·IP·포트가 무엇인지 이미 아는 **PC 상급자**. 클릭 순서보다 "이 선택이 나중에 어떤 청구서로 돌아오는가"를 다룹니다.
- 기준 환경: **DSM 7.2 이상** (2026-12 기준 최신 7.4.1, 7.3.x·7.2.2 병행 지원). 메뉴 이름이 버전마다 다르면 본문에 그 차이를 적었습니다.

> ⚠️ **중요 데이터는 작업 전에 반드시 따로 백업하세요.**
> 이 저장소의 체크리스트와 예제는 설정을 바꾸는 절차를 안내합니다. 스토리지 풀·볼륨·공유 폴더·패키지 설정 변경, 드라이브 교체·확장, 스냅샷 복원, SSH 작업은 되돌리기 어렵거나 실패 시 데이터가 사라질 수 있습니다.
> **RAID는 백업이 아니고, 스냅샷도 백업이 아닙니다.** 둘 다 같은 NAS·같은 전원·같은 계정에 묶여 있어 화재·랜섬웨어·"실수로 풀 삭제"를 막지 못합니다. 최소 한 부는 NAS 밖(외장 HDD, 다른 PC, 클라우드)에 두고, 손대기 전에 복원이 되는지 한 번 확인한 뒤 진행하세요.

## 이 저장소 쓰는 법

- 폴더 이름의 숫자는 **회차 번호**입니다. `01-`은 1회차, `02-`는 2회차입니다.
- 회차 글에서 "체크리스트", "예제", "스크립트"를 언급하면 해당 폴더에 파일이 있습니다.
- 체크리스트는 그대로 읽어도 되고, 복사해서 자기 NAS 이름·모델·드라이브 구성을 적어 넣으면 그대로 점검 기록이 됩니다.
- 모든 회차에 예제 파일이 있는 것은 아닙니다. 개념 설명이 중심인 회차는 폴더 없이 글만 있습니다.

## 전체 로드맵 — 8개 파트, 10회씩

기초 기능을 나열하는 대신, 파트마다 판단 기준과 "그래서 독자가 가져가는 것"을 정해 두었습니다.

| 파트 | 주제 | 회차 | 가져가는 것 |
| --- | --- | --- | --- |
| 1 | 첫 단추 — 하드웨어·파일시스템 | 1–10 | 내 NAS의 구조가 그림으로 그려진다 |
| 2 | 네트워크·원격 접속 | 11–20 | 집 밖에서도 안전하고 빠르게 |
| 3 | 계정·보안 | 21–30 | 열려 있는 문 목록을 직접 만든다 |
| 4 | 파일·협업·미디어 | 31–40 | 가족·팀이 실제로 쓰는 환경 |
| 5 | 백업·재해복구 | 41–50 | 지워져도, 타 버려도, 잠겨도 돌아온다 |
| 6 | Container Manager | 51–60 | 컨테이너를 '돌리는' 수준에서 '운영'하는 수준으로 |
| 7 | 셀프호스팅 실전 | 61–70 | 클라우드 하나는 실제로 대체 |
| 8 | 성능·자동화·운영 | 71–80 | 5년 굴려도 무너지지 않는 매뉴얼 |

파트 1의 회차 구성은 이렇게 갑니다.

| 회차 | 주제 |
| --- | --- |
| 1 | DSM 아키텍처와 80회 로드맵 — 시스템 파티션·스토리지 풀·볼륨·공유 폴더, Btrfs 첫 단추 |
| 2 | 모델 선택의 진실: DS725+·925+·1525+·1825+와 neo+, CPU·ECC·iGPU |
| 3 | 첫 부팅: DSM 설치, 관리자 계정, QuickConnect를 켤 것인가 |
| 4 | 스토리지 풀·볼륨·공유 폴더 3층 구조 |
| 5 | SHR vs RAID 5/6: 같은 4베이에서 용량이 왜 달라지나 |
| 6 | Btrfs vs EXT4: 스냅샷·체크섬·셀프힐링 |
| 7 | Btrfs의 대가: CoW 단편화, RAM, 볼륨 크기 한계 |
| 8 | SMART 읽는 법과 데이터 스크러빙 |
| 9 | SSD 캐시와 M.2 풀 |
| 10 | 24/7 운영: HDD 슬립, 팬, 전력, UPS |

## 회차별 예제 폴더

| 회차 | 폴더 | 파일 | 내용 |
| --- | --- | --- | --- |
| 1 | [`01-dsm-btrfs-shr/`](01-dsm-btrfs-shr/) | `checklist.md` | Btrfs·SHR 첫 단추 점검 체크리스트 — Btrfs 체크섬·스냅샷 확인, SHR vs RAID 5 용량 계산, UPS·백업 기본 원칙, 5분 점검표 |
| 2 | [`02-model-selection-cpu-ecc-igpu/`](02-model-selection-cpu-ecc-igpu/) | `checklist.md` | 모델 선택의 진실 체크리스트 — DS725+·925+·1525+·1825+ & neo+ 스펙 비교, iGPU·트랜스코딩 분리 기준, ECC/비ECC 혼용 주의점 |
| 3 | [`03-first-boot-dsm-admin-quickconnect/`](03-first-boot-dsm-admin-quickconnect/) | `checklist.md` | 첫 부팅·DSM 설치 체크리스트 — admin 비활성화 확인, 자동 업데이트 정책, QuickConnect vs Tailscale 트레이드오프, 최소 권한 잠금 |
| 4 | [`04-storage-pool-volume-shared-folder/`](04-storage-pool-volume-shared-folder/) | `checklist.md` | 스토리지 풀·볼륨·공유 폴더 3층 구조 체크리스트 — 단일 vs 다중 볼륨 판단 기준, Btrfs 할당량·CoW 예외, LVM/Btrfs 읽기 전용 확인 명령 |

새 회차 글과 함께 폴더가 추가됩니다. 예정된 예제 폴더는 글 발행 후 이 표에 올라옵니다.

## 참고 자료

- Synology Knowledge Center — [What are drive partitions?](https://kb.synology.com/en-global/DSM/tutorial/What_are_drive_partitions)
- Synology Knowledge Center — [What is Synology Hybrid RAID (SHR)?](https://kb.synology.com/en-global/DSM/tutorial/What_is_Synology_Hybrid_RAID_SHR)
- Synology Knowledge Center — [RAID implementation for Btrfs on Synology NAS](https://kb.synology.com/en-us/DSM/tutorial/What_was_the_RAID_implementation_for_Btrfs_File_System_on_SynologyNAS)
- Synology Knowledge Center — [Maximum single volume size](https://kb.synology.com/en-global/DSM/tutorial/Why_does_my_Synology_NAS_have_a_single_volume_size_limitation)
- Synology — [DSM Release Notes](https://www.synology.com/releaseNote/DSM)

잘못된 내용이나 버전 차이를 발견하면 저장소 이슈 또는 블로그 댓글로 알려 주세요. 확인해서 고치겠습니다.
