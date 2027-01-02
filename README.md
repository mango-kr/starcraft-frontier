# 스타크래프트 프론티어 (StarCraft FRONTIER)

스타크래프트 리마스터 오리지널·브루드워 캠페인을 로그라이크 방식으로 즐기는 비공식 무료 모드입니다.

## [최신 공개 테스트 릴리스 — v0.9.22](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.22)

1. 게임과 실행기를 닫고 기존 `sc1/frontier_data` 폴더를 통째로 백업하세요. 외부 기록은 기본 `.sqlite3`와 짝이 되는 `_frontier.sqlite3`를 함께 보관하세요.
2. [0.9.22 공개 테스트](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.22)에서 `StarCraft_FRONTIER_0.9.22.zip`과 `SHA256SUMS.txt`를 받으세요. GitHub의 자동 생성 Source code는 실행판이 아닙니다.
3. ZIP을 비어 있는 **새 폴더**에 모두 풀고 `Start_Campaign.exe`를 실행하세요.
4. 게임 경로를 확인하세요. **같은 게임 경로에서 설치하거나 업데이트하면 기존 패치가 교체됩니다.** 기존 패치를 유지하려면 별도 게임 설치 경로를 사용하세요.

Windows 64비트, 스타크래프트 리마스터 한국어 1.23.10.13515 싱글 캠페인 전용입니다. 원본 캠페인 지도와 게임 그래픽 데이터는 포함하지 않습니다.

기존 기록은 실행기의 **이전 버전 기록 가져오기**로 복사해 이어가세요. 이전 폴더는 보관하고, 새 버전에서 저장한 기록은 구버전에서 열지 않는 것을 권장합니다.

배포 ZIP의 SHA-256 및 검사 결과는 [릴리스 페이지](https://github.com/mango-kr/starcraft-frontier/releases/latest)에서 확인할 수 있습니다. 보안 경고가 발생하면 실행하지 말고 탐지명과 파일명을 제보해 주세요.

## 주요 특징

- 처치 점수 기반 레벨과 캠페인 누적 성장
- 다양한 유닛별 특수 증강, 공통 능력치, 5등급 무작위 수치
- 최대 6발의 배틀크루저 다중 포격을 비롯한 새로운 공격 방식과 전투 연출
- 위험 계약, 보급 보상, 점점 강해지는 적군과 추가 공세
- 일반·정예 공세 타이머, 레벨업 효과음 및 연출
- 증강 선택창과 실행기 개편
- 난이도 4단계 및 HUD 1~2배속 조절
- 정보창 접기/펼치기 및 레벨업 시 자동 표시
- 경험치 표시 영역 클릭으로 보유 증강 및 누적 능력치 확인
- 보유 특수 증강을 클릭하면 세부 효과와 현재·최대 강화량 확인
- 지원 미션에서 `ESC` 키로 승리 대사 생략 `ON / OFF` 토글

## 버그 제보 / 개선 건의

사용 버전, 종족, 미션, 증강과 발생 상황을 함께 알려주시기 바랍니다. 설치 오류는 표시된 오류 메시지도 함께 부탁드립니다.

[GitHub Issues](https://github.com/mango-kr/starcraft-frontier/issues) 또는 mango-kr@dotmail.com

개편: 망고(MANGO). Blizzard의 공식 제품이 아닌 비공식 팬 모드입니다.

## 업데이트 내역

- **[0.9.22](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.22)** (2027-01-03): 고난도 입구 정체 시 총 물량과 부하 증가를 막는 치환형 우회 대응으로 개편하고, 이탈 개체 정리 타임아웃·반복 안내 완화를 적용했습니다. 원작 대규모 교전 중 일부 후반·최종 미션의 이벤트 감시·대기 타이머가 멈추던 오류를 수정하고, 각 에피소드 최종 미션의 발동 타이밍 재조정 및 공세 연동을 보완했습니다. 오프라인 빌드·전체 회귀 검사·패키징 검증을 통과했으며, 실게임·FPS는 공개 테스트에서 확인 중입니다.
- **[0.9.21](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.21)** (2027-01-03): BW 프로토스 3(M403) 대체 지상 출현점 추가, M405·M502 대공 조건부 공중 추격 추가, M309·M506 지연 기지 후반 공세 지연 단축, M404 어려움·악몽 시작 시각 및 물량 조정, M201 첫 공세 90초 통일, 스케줄러 오류(겹침 분리·차단 재시도·XP 배율 충돌·쉬움 시계·빈 예고)를 수정했습니다. 초·중반·보통·쉬움은 0.9.20을 유지하며 어려움·악몽 후반은 정예·돌발 압박 중심으로 조정했고, 드라군 위상탄 연발(371)을 하향 조정(추가탄 50%→35%, 3타 추가 피해 40~100%→30~75%)했으며 공세·상태 감시 최적화를 반영했습니다. 오프라인 빌드·전체 회귀 검사·패키징 검증을 통과했으며, 실게임·FPS는 공개 테스트에서 확인 중입니다.
- **[0.9.20](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.20)** (2027-01-02): 후반부 일부 적 유닛이 정상적으로 공격하지 않던 문제를 수정하고, 후반부 일부 특수 적의 내구도와 전투 강도·긴장감을 보완했습니다. 전체 특수 증강 111종의 문구를 자연스럽게 정리해 인게임 카드 표시와 동기화하고 `셔틀 강습 투입` 회복량 표기 오류(`40%` → `12.5~40%`) 등 일부 조건·수치 표기를 수정했으며, 드라군 대형 위상탄 점검용 진단 로그(`DRAGOON610_DIAG`)를 추가했습니다. 오프라인 빌드·전체 회귀 검사·패키징 검증을 통과했으며, 실게임·FPS는 공개 테스트에서 확인 중입니다.
- **[0.9.19](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.19)** (2027-01-02): 흡혈 구조(초당 8% 상한, 주 표적 100%·추가/광역/관통/생성 30%, 롤 수치 하향)와 공용 능력치 상한을 현실화하고, 악몽 난이도 정예·특수 공세 피격 시 3초간 회복 억제(체력 `-40%`, 보호막 재생 `-20%`)를 적용했습니다. 기존 대사 생략 지원 미션에서 `ESC` 키 토글을 추가했습니다. 구버전 기록의 상한 초과 수치는 오류·삭제 없이 보존되며 전투 계산에서만 신규 상한이 적용됩니다.
- **[0.9.18](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.18)** (2027-01-01): 히드라리스크 부식성 독낭(337)의 기본 가시 발사체와 3초 독 피해·시너지를 유지한 채 48% 축소 플레이그 착탄 연출을 안전 경로로 복구했습니다. 재플레이 임무 정산 순서·저장 응답 복구·잠금 경합 대기를 보강하고, 증강 선택의 마지막 카드 요약 보존과 빈 응답 래치 방지를 반영했습니다. 오프라인 통합 빌드·회귀·내장 실행 환경 검사를 통과했으며, 실게임·FPS는 공개 테스트에서 확인 중입니다. 캠페인 진행 정지(테란 7·브루드워 프로토스 5) 및 FPS 추가 개발은 후속 버전으로 보류했습니다.
- **[0.9.17](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.17)** (2026-12-31): 부식성 독낭 100% 전용 연출을 잠시 제외하고 3초 독 피해를 유지했습니다. 테란·프로토스 공격 후속 처리와 발키리 지상 유도탄 연사를 보완하고, 삼중 야마토 수동 미사일 3발과 기본 비용 50을 적용했으며 핵탄 저격 등 중복 연출 처리를 줄였습니다. 자동 회귀 검사와 63개 임무 모의 진행을 통과했습니다.
- **[0.9.16](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.16)** (2026-12-30): 발키리 연속 사격 중 유닛 교체·초기화 오류와 창 재생성 시 남던 HUD·선택창 상태를 수정하고, 저장 DB 잠금 복구와 유닛 표시 계산·실행기를 최적화했습니다. 테란 7 임무 스킵 추적용 진단을 추가했습니다.
- **[0.9.15](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.15)** (2026-12-30): 게임·실행기 연결 응답 시간 초과 시 안내 메시지를 개선하고 `설정 → 연결 상태`에서 다시 연결하는 방법을 안내했습니다. (게임 바이너리·지도·증강·난이도는 0.9.14와 동일)
- **[0.9.14](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.14)** (2026-12-29): 발키리 공격 애니메이션 충돌 분리, 커세어 지상 광자탄 공격속도 적용 수정, 증강 선택 후 복귀 재시도 및 선택창 격리 개선. 손상된 선택지·생산속도 보급 상한 검증 강화, 기지 없는 미션의 자원 보상 이월 및 가속 공세 위험계약 설명 수정을 반영했습니다.
- **[0.9.13](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.13)** (2026-12-29): 필수 그래픽 자원 목록·매니페스트 무결성 검사를 강화하고, 브루드워 테란 2·저그 6 동시 승패 충돌 오류, 세션 간 완료 요청 오인식 방지 및 크래시 진단 기록을 개선했습니다.
- **[0.9.12](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.12)** (2026-12-29): 설치 폴더의 `native_plugin.dll` 등 파일 누락에 대응하는 **손상된 패치 복구** 기능을 추가하고, 설치·업데이트 시 최종 폴더 재검증과 실패 시 이전 정상 설치 자동 복원을 강화했습니다.
- **[0.9.11](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.11)** (2026-12-29): 0.9.10의 그래픽 자산(448/932번) 오분류로 인한 설치 파일 검증 실패를 수정하고 배포·설치 검증 절차를 일치시켰습니다.
- **[0.9.10](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.10)** (2026-12-29): 저그 유닛 생성·변태 그래픽 자원 충돌 분리, 브루드워 프로토스 7 기본 배치 다크 아칸 증강 공격 수정, Alt+Tab 복귀 입력 복구 및 PrintScreen 합성 스크린샷(`FRONTIER_*.png`) 저장을 추가했습니다. *(설치 검증 오류로 0.9.11 이상 사용 권장)*
- **[0.9.9](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.9)** (2026-12-29): 다크 아칸 마인드 컨트롤 이후 공격 본체 이미지가 누락되던 문제를 복구하도록 개선했습니다.
- **[0.9.8](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.8)** (2026-12-29): 드라군 대형 위상탄·아콘 사이오닉 충격파·스카웃 이동 사격·커세어 연쇄 공격 및 아콘 기본 연출을 개선하고, 캐리어 정화 광선 표시 위치와 설명을 보완했습니다. 독립 그래픽 자원 검증을 추가했습니다.
- **[0.9.7](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.7)** (2026-12-28): 쉬움 난이도의 공세 주기·규모·적 성장·영웅 조건을 완화하고 실행기 선택 화면에서 난이도별 기준을 확인할 수 있게 개선했습니다. 오리지널 저그 4 케리건 부화 패배 판정 오류를 수정했습니다.
- **[0.9.6](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.6)** (2026-12-28): 캐리어 편대 전술·정밀 요격·정화 광선 증강을 개편하고, 마우스 캡처 환경에서도 상단 정보창 클릭이 전달되도록 개선했습니다.
- **[0.9.5](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.5)** (2026-12-27): 정예 처치 보상 알림 누락 수정, 저그 초반(1~5레벨) 증강 쏠림 완화, 정보창 접기/펴기와 대사 생략 ON/OFF를 하단 기능 바로 통합했습니다.
- **[0.9.4](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.4)** (2026-12-27): 커세어 신규 광자탄·히드라 관통 가시 그래픽, 다크아콘 공격 기능, EMP 연출 및 방어 건물 증강을 개편했습니다. 정예 영웅 등장 확대, 공세 지원 유닛 누적 개선, 광물 배치 보완, 승리 대사 단축 옵션 및 설치·리소스 검사 오류 수정을 반영했습니다.

- **[0.9.3](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.3)** (2026-12-27): 리트 시 재추첨, 뮤탈 분열 산성탄 처리 오류, 602/611 공세 충돌 방지, 보급 숫자키 중복 입력 및 설치·기록 복구 안정성 개선.
- **[0.9.2](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.2)** (2026-12-27): 다크아콘·아콘·질럿·캐리어·셔틀 증강 개편, 141개 카드 코드 점검, 기본 연구·업그레이드 해금 보완, 흡혈·보급 오류 수정, 정보창 접기/펼치기 및 배속·설명 잘림 개선.
- **[0.9.1](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9.1)** (2026-12-27): 캠페인 진입 정지 수정, 배속 5단계 안정화, 상단 HUD 균일 간격 적용.
- **[0.9](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.9)** (2026-12-27): 난이도 4단계, 위험계약 보상 다양화, 선택창 및 미션 전환 안정성 개선. *(임시 배포 중단 — 최신 버전 이용 권장)*
- **[0.8](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.8)** (2026-12-26): HUD 위치 및 공세 타이머 개선, 주요 전투 이펙트 탄착·크기 정리, 증강 선택 편향 완화, 일부 미션 미네랄 이동 경로 수정.
- **[0.7](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.7)** (2026-12-26): 적 체력 성장 속도 완화, 공격력 성장 조정 및 실제 강화 공격력 툴팁 표시 개선. 공세 물량·간격 유지.
- **[0.6](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.6)** (2026-12-26): 기지 없는 미션의 공세 생성·타이머 오류 수정, 추격 공세 물량 증가, 스톰 범위 확대와 아군 피해 면역, 방어 건물 5종 증강 개선.
- **[0.5](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.5)** (2026-12-26): 적 성장 상한, 시즈 변신 체력, 정예 처치 경험치, 증강·보급 선택 오류, 스카우트 분신 보급 누수 수정 및 브루드워 저그 첫 미션 추가 추격 공세 제외.
- **[0.4](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.4)** (2026-12-26): 적 성장과 공세 밸런스 개편, 중복 증강 통합, 공세 타이머·레벨업 연출·보급 숫자키 선택 개선.
- **[0.3](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.3)** (2026-12-26): 특수 증강 19종 추가, 공격 연출 및 시즈 모드 이동·정보창 오류 개선.
- **[0.2.6](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.6-beta.1)** (2026-12-25): 미션 목표·승리 판정과 에너지 소비량 표시 개선.
- **[0.2.5](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.5-beta.1)** (2026-12-25): 에너지 소모 감소 및 증강 선택창 오류 개선.
- **[0.2.4](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.4-beta.1)** (2026-12-25): 캠페인 기록 이전, 역병·리콜·러커 증강 개선.
- **[0.2.3](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.3-beta.1)** (2026-12-25): 증강 선택창, 2회차·비밀 미션, 성장 밸런스 개선.
- **[0.2.2](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.2-beta.1)** (2026-12-25): 미션 종료·증강 선택·보상 복구 개선.
- **[0.2.1](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.1-beta.1)** (2026-12-25): 보유 특수 증강 상세 정보 기능 추가.
- **[0.2](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.2.0-beta.1)** (2026-12-25) / **[0.1](https://github.com/mango-kr/starcraft-frontier/releases/tag/v0.1.0-beta.1)** (2026-12-24): 초기 공개 테스트.

이전 0.2 이하 ZIP 배포는 종료했습니다. 최신 공개 테스트를 권장하며, 변경 이력과 이전 버전은 [릴리스 목록](https://github.com/mango-kr/starcraft-frontier/releases)에서 확인할 수 있습니다.
