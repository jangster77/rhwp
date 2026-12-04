# RHWP PR #9851·#9852 한컴 기준 인쇄본

두 PR에서 공개한 합성 HWP/HWPX를 Windows 10 Pro 22H2 (10.0.19045.6466)의 데스크톱 한컴 2020 (11.0.0.9172)에서 MCP를 통해 Hancom PDF로 인쇄했습니다. 원본 용지·방향, 100%, 1-up, 전체 쪽입니다.
MCP의 실제 인쇄 모드는 `hancom2020_pdf_driver_one_up`, 인쇄 method는 `0`입니다.

[입력 및 PDF SHA-256, 제품 빌드, MCP 영수증, 쪽수와 PDF 글꼴](receipts.json)

| 원본 | 한컴 PDF | 전체 쪽수 | PDF에 기록된 글꼴 |
| --- | --- | ---: | --- |
| [equation-behind.hwp](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9670/equation-behind.hwp) | [PDF](issue9670/hwp/equation-behind-2020.pdf) | 1 | HCRBatang, HyhwpEQ |
| [equation-behind.hwpx](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9670/equation-behind.hwpx) | [PDF](issue9670/hwpx/equation-behind-2020.pdf) | 1 | HCRBatang, HyhwpEQ |
| [equation-front.hwp](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9670/equation-front.hwp) | [PDF](issue9670/hwp/equation-front-2020.pdf) | 1 | HCRBatang, HyhwpEQ |
| [equation-front.hwpx](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9670/equation-front.hwpx) | [PDF](issue9670/hwpx/equation-front-2020.pdf) | 1 | HCRBatang, HyhwpEQ |
| [equation-square.hwp](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9670/equation-square.hwp) | [PDF](issue9670/hwp/equation-square-2020.pdf) | 1 | HCRBatang, HyhwpEQ |
| [equation-square.hwpx](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9670/equation-square.hwpx) | [PDF](issue9670/hwpx/equation-square-2020.pdf) | 1 | HCRBatang, HyhwpEQ |
| [plane-before.hwp](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9770/plane-before.hwp) | [PDF](issue9770/hwp/plane-before-2020.pdf) | 1 | HCRBatang |
| [plane-before.hwpx](https://github.com/turbobit/rhwp/blob/ee15d934ffb6962c91056de521c0258d34760cb9/samples/issue9770/plane-before.hwpx) | [PDF](issue9770/hwpx/plane-before-2020.pdf) | 1 | HCRBatang |

부동 수식 6종의 원본 SHA-256은 두 PR에서 각각 동일했습니다. PDF의 글꼴 이름은 `pdffonts`에서 확인했습니다. 도형 윤곽으로 인쇄된 글리프는 PDF 글꼴 표에 나타나지 않을 수 있습니다.

MCP의 입력 처리 표식은 HWP에서 `scripts_disabled`, HWPX에서 `none`이었습니다. 두 형식 모두 동일한 Hancom PDF Print 모드로 출력했습니다.
