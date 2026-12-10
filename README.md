# 3-Level Voltage Warning System

STM32 기반 3단계 전압 위험 감지 및 경보 시스템으로, 입력 전압을 1 kHz로 샘플링하여 위험 상태에 따라 PWM 듀티와 LED 점멸을 제어하고 UART로 상태를 출력하며 IWDG를 이용해 비정상 정지 시 자동으로 재시작한다.

## 1. 개발 환경 및 시스템 사양

- 실보드: NUCLEO-F103RB (STM32F103RB)
- 시뮬레이션: Proteus (STM32F103C8)
- 개발 환경: STM32CubeMX, VS Code, PlatformIO, STM32 HAL (C)
- 계측 장비: Analog Discovery 2 (WaveForms)
- 시스템 클럭: SYSCLK 72 MHz, APB1 36 MHz, APB2 72 MHz

| 주변장치 | 핀 및 자원 | 핵심 설정값 |
| --- | --- | --- |
| ADC | ADC1_IN0 (PA0), TIM3 TRGO | 1채널, 12bit, 0~3.3 V, 1 kHz, ADC 클럭 12 MHz, Sampling Time 55.5 cycles, TIM3 PSC=71, ARR=999 |
| PWM | TIM1_CH1 (PA8) | 20 kHz, PSC=0, ARR=3599, CCR=720/1800/2880 |
| UART | USART2 (PA2 TX, PA3 RX) | 115200 bps, 8N1, 1초 주기 상태 출력 |
| GPIO | PA5 (LED), PA4 (ADC_TICK) | LED OFF/1 Hz/4 Hz, ADC 변환 완료마다 PA4 토글 |
| IWDG | LSI, PC13 (B1 테스트 버튼) | 공칭 40 kHz, Prescaler=64, Reload=624, 공칭 타임아웃 1초 |

## 2. 시스템 동작

| 위험 상태 | 입력 전압 (이상적 기준) | ADC 코드 | PWM Duty | LED |
| --- | --- | --- | --- | --- |
| NORMAL | 0 V 이상, 1.1 V 미만 | 0~1364 | 20% | OFF |
| WARNING | 1.1 V 이상, 2.2 V 미만 | 1365~2729 | 50% | 1 Hz 점멸 |
| DANGER | 2.2 V 이상, 3.3 V 이하 | 2730~4095 | 80% | 4 Hz 점멸 |

1. TIM3의 1 kHz 트리거에 따라 ADC1이 PA0의 입력 전압을 변환한다.
2. ADC 변환 완료 인터럽트에서 측정값과 샘플 수를 저장하고 PA4를 토글한다.
3. 메인 루프에서 ADC 값을 기준으로 위험 상태를 판정하고 TIM1의 CCR 및 PA5 LED를 제어한다.
4. USART2로 ADC 값, 전압, 위험 상태, PWM 듀티, LED 모드 및 샘플 수를 1초마다 출력한다.
5. ADC 변환 카운트가 증가할 때 IWDG를 주기적으로 갱신한다. B1 버튼으로 강제 정지를 발생시키면 Watchdog 리셋 후 UART에 `[BOOT] IWDG RESET` 메시지를 출력한다.

## 3. 회로도 및 검증 자료

![Proteus 회로도](schematic/Voltage_warning_circuit.png)

| 검증 항목 | 설계값 | 확인 결과 |
| --- | --- | --- |
| PWM 주파수 | 20 kHz | AD2 실측 약 20 kHz |
| PWM 듀티 | 20%, 50%, 80% | AD2 실측 각각 약 20%, 50%, 80% |
| ADC 샘플링 | 1 kHz | PA4 구형파 500 Hz 확인 (에지 간격 1 ms) |
| UART | 115200 bps, 8N1 | PC 터미널 상태 출력 확인 |
| IWDG | 공칭 1초 타임아웃 | 강제 정지 후 리셋 메시지 및 상태 출력 재개 확인 |

- [Proteus 시뮬레이션 캡처](docs/proteus/)
- [실보드 및 AD2 실측 자료](docs/hardware/)
- [디버깅 및 IWDG 리셋 자료](docs/debugging/)

## 4. 저장소 구성 및 실행 방법

| 경로 | 내용 |
| --- | --- |
| `firmware/` | 펌웨어 소스코드, CubeMX 설정 및 PlatformIO 설정 |
| `proteus/` | Proteus 시뮬레이션 프로젝트 (.pdsprj) |
| `schematic/` | 회로도 |
| `docs/` | 시뮬레이션, 실측 및 디버깅 캡처 |

**실보드 실행**

1. 저장소를 Clone하고 VS Code에서 `firmware/` 폴더를 연다.
2. PlatformIO에서 `nucleo_f103rb` 환경을 Build한다.
3. Nucleo 보드를 USB로 연결하여 Upload하고 Serial Monitor를 115200 bps로 설정한다.
4. AD2와 Nucleo의 GND를 공통으로 연결하고 PA0에 0~3.3 V 범위의 입력을 인가한다.

**Proteus 실행**

1. 위 PlatformIO Build를 먼저 수행하여 `firmware/.pio/build/nucleo_f103rb/firmware.elf`를 생성한다.
2. `proteus/Voltage_warning_system.pdsprj`를 연다.
3. STM32F103C8의 Program File이 생성된 ELF 파일을 상대경로로 참조하는지 확인하고 시뮬레이션을 실행한다.

## 5. 시연 동영상

- YouTube 링크: 업로드 후 추가 예정
- 공개 방식: 영상 업로드 시 확정 예정