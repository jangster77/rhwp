# PR #9853·#9854·#9857 한컴 기준 인쇄본

Windows 10 Pro 22H2(19045.6466)에서 데스크톱 한컴 2024(13.0.0.4225)와 2020(11.0.0.9172)의 Hancom PDF로 인쇄했습니다.
원본 용지·방향, 100%, 1-up, 전체 쪽입니다. 두 엔진에서 Hancom PDF Print method 0과 실제 출력 경로를 확인했습니다.

[PDF별 원본·결과 SHA-256, 실제 인쇄 모드, 쪽수 및 포함 글꼴](receipts.json)

## PR #9853

| 검증 입력 | 한컴 2024 | 한컴 2020 |
| --- | --- | --- |
| [signed-offset-before.hwp](https://github.com/turbobit/rhwp/blob/57c6466d5bde251201fb1285e1b719d99b89657e/samples/issue9771/signed-offset-before.hwp) | [1쪽 PDF](pr-9853/original/hwp/signed-offset-before-2024.pdf) | [1쪽 PDF](pr-9853/original/hwp/signed-offset-before-2020.pdf) |
| [signed-offset-after.hwp](https://github.com/turbobit/rhwp/blob/57c6466d5bde251201fb1285e1b719d99b89657e/samples/issue9771/signed-offset-after.hwp) | [1쪽 PDF](pr-9853/original/hwp/signed-offset-after-2024.pdf) | [1쪽 PDF](pr-9853/original/hwp/signed-offset-after-2020.pdf) |
| [signed-offset-before.hwpx](https://github.com/turbobit/rhwp/blob/57c6466d5bde251201fb1285e1b719d99b89657e/samples/issue9771/signed-offset-before.hwpx) | [1쪽 PDF](pr-9853/original/hwpx/signed-offset-before-2024.pdf) | [1쪽 PDF](pr-9853/original/hwpx/signed-offset-before-2020.pdf) |
| [signed-offset-after.hwpx](https://github.com/turbobit/rhwp/blob/57c6466d5bde251201fb1285e1b719d99b89657e/samples/issue9771/signed-offset-after.hwpx) | [1쪽 PDF](pr-9853/original/hwpx/signed-offset-after-2024.pdf) | [1쪽 PDF](pr-9853/original/hwpx/signed-offset-after-2020.pdf) |

## PR #9854

| 검증 입력 | 한컴 2024 | 한컴 2020 |
| --- | --- | --- |
| [re-03-latin-only-hancom.hwp](https://github.com/edwardkim/rhwp/blob/d8ef16c0cb3c5939be891f994221cc67b56d7625/samples/re-03-latin-only-hancom.hwp) | [1쪽 PDF](pr-9854/original/hwp/re-03-latin-only-hancom-2024.pdf) | [1쪽 PDF](pr-9854/original/hwp/re-03-latin-only-hancom-2020.pdf) |
| [inner-table-01.hwp](https://github.com/edwardkim/rhwp/blob/d8ef16c0cb3c5939be891f994221cc67b56d7625/samples/inner-table-01.hwp) | [2쪽 PDF](pr-9854/original/hwp/inner-table-01-2024.pdf) | [2쪽 PDF](pr-9854/original/hwp/inner-table-01-2020.pdf) |
| [inner-table-01-same-spacing.hwp](inputs/inner-table-01-same-spacing.hwp) | [2쪽 PDF](pr-9854/same-spacing/hwp/inner-table-01-same-spacing-2024.pdf) | [2쪽 PDF](pr-9854/same-spacing/hwp/inner-table-01-same-spacing-2020.pdf) |
| [inner-table-01-same-spacing.hwpx](inputs/inner-table-01-same-spacing.hwpx) | [2쪽 PDF](pr-9854/same-spacing/hwpx/inner-table-01-same-spacing-2024.pdf) | [2쪽 PDF](pr-9854/same-spacing/hwpx/inner-table-01-same-spacing-2020.pdf) |
| [re-03-latin-only-hancom-same-spacing.hwp](inputs/re-03-latin-only-hancom-same-spacing.hwp) | [1쪽 PDF](pr-9854/same-spacing/hwp/re-03-latin-only-hancom-same-spacing-2024.pdf) | [1쪽 PDF](pr-9854/same-spacing/hwp/re-03-latin-only-hancom-same-spacing-2020.pdf) |
| [re-03-latin-only-hancom-same-spacing.hwpx](inputs/re-03-latin-only-hancom-same-spacing.hwpx) | [1쪽 PDF](pr-9854/same-spacing/hwpx/re-03-latin-only-hancom-same-spacing-2024.pdf) | [1쪽 PDF](pr-9854/same-spacing/hwpx/re-03-latin-only-hancom-same-spacing-2020.pdf) |

행간 재적용본은 #9854의 정확한 head에서 본문 첫 문단 160%, 직접 셀 180%, 중첩 셀 130%를 각각 다시 적용한 RHWP HWP·HWPX 저장본입니다. 두 형식 모두 편집 없이 같은 방식으로 저장한 대조군과 파일 바이트가 일치했으며, 다시 열어 각 행간을 확인했습니다. 원본과 RHWP 저장본은 각각 한컴으로 인쇄했습니다.

## PR #9857

| 검증 입력 | 한컴 2024 | 한컴 2020 |
| --- | --- | --- |
| [rank-upper-before.hwp](https://github.com/turbobit/rhwp/blob/15c1c75de669c20b4eb13843cd6a41aa5b2a34aa/samples/issue9810/rank-upper-before.hwp) | [1쪽 PDF](pr-9857/original/hwp/rank-upper-before-2024.pdf) | [1쪽 PDF](pr-9857/original/hwp/rank-upper-before-2020.pdf) |
| [rank-upper-after.hwp](https://github.com/turbobit/rhwp/blob/15c1c75de669c20b4eb13843cd6a41aa5b2a34aa/samples/issue9810/rank-upper-after.hwp) | [1쪽 PDF](pr-9857/original/hwp/rank-upper-after-2024.pdf) | [1쪽 PDF](pr-9857/original/hwp/rank-upper-after-2020.pdf) |

글꼴 명칭은 PDF에 기록된 이름입니다. HWP의 MCP 문서 스크립트 비활성화 표식과 HWPX의 입력 처리 상태는 각 영수증에 기록했습니다.
