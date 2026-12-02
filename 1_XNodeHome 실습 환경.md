# XNode Home 실습 환경
IoT 센서가 부착된 장비는 온도, 습도, 압력, 진동 등 다양한 데이터를 실시간으로 수집하여 전송하며, 이렇게 수집된 데이터를 분석함으로써 생산 공정의 효율성을 극대화하고 불량률을 감소시키며 생산량을 최적화할 수 있습니다.   
또한, IoT 데이터 기반의 공정 자동화를 통해 특정 조건 충족 시 기계의 자동 작동 또는 정지 설정이 가능해져 인적 오류를 줄이고 생산 속도를 향상시킬 수 있으며, 장비 상태를 실시간으로 모니터링하여 고장을 사전에 예측하고 예방함으로써 장비 수명 연장 및 갑작스러운 고장으로 인한 생산 차질을 최소화합니다.

산업별 IoT 기술 적용 사례는 다음과 같습니다.

- 제조업: 스마트 팩토리 구축을 통해 생산 공정의 효율성을 극대화하고, 불량률을 최소화하며, 생산성 향상
- 에너지 산업: 스마트 그리드를 구축하여 에너지 효율을 높이고, 전력 공급의 안정성 향상 
- 물류 산업: 물류 추적 및 관리를 자동화하여 물류 효율성을 높이고, 배송 시간 단축
- 농업: 스마트 팜을 구축하여 작물의 생육 환경을 최적화하고, 생산량 증대

## 플랫폼 구성
XNode Home은 가정, 사무실, 공장 등에 설치된 인터넷 기반 자동 설비 제어에 필요한 소프트웨어 기술 학습을 위한 플랫폼입니다. IoT 모트(mote)와 IoT 모트가 내장된 Auto 제어기, 엣지 게이트웨이, 전원 공급기, IoT 모트용 확장 모듈과 Auto 제어기용 주변장치 등으로 구성됩니다.  

<img src="res/xnode_home.png" width=800px>

### IoT 모트
IoT 모트는 먼지(mote)라는 단어에서 유래했으며, 작고 분산된 무선 센서 노드를 지칭하는 용어로 널리 사용됩니다. 따라서 무선 센서 네트워크(WSN) 또는 사물 인터넷(IoT) 환경에서 데이터를 수집하고 전송하는 데 사용되는 작은 장치라고 할 수 있습니다  

무선 저전력 IoT 통신 기술(Zigbee V3.0)이 내장된 저전력 MCU(Microcontroller Unit)와 배터리, 조도 센서(Illuminace), 온도/습도/기압/가스 통합 환경 센서(TPHG), 사용자 LED, 확장 포트로 구성되며, 프로그래밍 언어는 파이썬의 하위 집합인 마이크로파이썬(MicroPython)을 사용합니다.

<img src="res/iot_mote.png" width=480px>

XNode Home은 3개의 IoT 모트를 제공하며, 각 IoT 모트는 다음과 같은 구성을 갖습니다.

- Zigbee와 BLE 무선 통신 기술이 내장된 Silicon Labs의 Cortex M4 MCU 사용
- XBee의 Zigbee V3 및 BLE 소프트웨어 스택 탑재
- LiPo 타입 3.7V 내장 배터리로 운영
- USB B 타입 포트를 통해 배터리를 충전하거나 PC와 통신
- 공급 전압 측정(Battery)을 비롯해 조도, 온도/기압/습도/가스 통합 측정 센서 내장
- 전원 켜짐과 배터리 충전 중을 표시하는 LED와 사용자 정의 LED 내장
- 전원 스위치 및 리셋 버튼 내장
- 전용 26핀 확장 커넥터로 기능을 확장하는 추가 모듈 지원

**IoT 모트 확장 커넥터** 

![Ext Connector](res/mote_ext_connect.png)

### IoT 모트용 확장 모듈
확장 모듈은 IoT 모트의 26핀 확장 커넥터를 통해 연결되어, 센서 연결, 통신 인터페이스 확장 등 IoT 모트의 기능을 확장하고, 특정 프로젝트에 필요한 맞춤형 기능을 제공합니다.


| 모듈명 | 이미지 | 핵심 구성 및 작동 원리 | 주요 활용 분야 |
| :---: | :---: | :--- | :--- |
| **BASIC 모듈** | <img src="res/ext_basic.png" width="100"> | LED, 버튼, 부저 등 필수 입출력 요소를 하나로 통합하여 별도 부품 없이 간단한 인터페이스를 빠르게 구성할 수 있도록 설계됨 | 간단한 기능 테스트, 시제품(프로토타입) 제작 |
| **PIR 모듈** | <img src="res/ext_pir.png" width="100"> | 수동형 적외선(PIR) 센서 내장. 자체적으로 적외선을 방출하지 않고 주변 환경(사람·동물)에서 방출되는 적외선 변화를 감지하여 작동함 | 보안 시스템, 자동 조명, 자동문 등 움직임 감지 |
| **IRTHERMO 모듈** | <img src="res/ext_irthermo.png" width="100"> | 적외선 온도 센서 내장. 물체에서 방출되는 적외선 복사 에너지를 감지해 직접 접촉하지 않고 온도를 측정하는 비접촉식 방식 | 산업 현장 및 일상생활의 비접촉 온도 측정 |
| **IMU 모듈** | <img src="res/ext_imu.png" width="100"> | 관성 측정 장치(IMU) 내장. 가속도계, 자이로스코프, 지자기 센서(자력계)를 결합하여 3차원 공간에서의 물체 움직임과 방향을 정밀 측정함 | 스마트폰, 드론, 로봇, 자동차 내비게이션 |
| **GPS 모듈** | <img src="res/ext_gps.png" width="100"> | GPS 수신기 내장. 최소 4개 이상의 위성 신호 도달 시간 차이를 측정해 거리를 구하고, 삼변 측량(Trilateration) 원리로 3차원 위치(위도·경도·고도)를 계산함 | 내비게이션, 측량, 지도 제작, 시간 동기화 |


### Auto 제어기
Auto 제어기는 릴레이, PWM 컨트롤러, IO 포트를 통해 산업 현장의 다양한 장치를 제어할 수 있습니다. 릴레이를 이용하여 12V 조명이나 환풍기를 켜고 끌 수 있으며, PWM 컨트롤러로는 12V 조명의 밝기나 DC 모터의 속도를 정밀하게 조절할 수 있습니다. 또한, IO 포트를 통해 3.3V 스위치, 가스 누설 감지 센서 등을 연결하여 다양한 상황을 감지하고 대응할 수 있습니다. 
Auto 제어기의 두뇌에 해당하는 IoT 모트는 배터리 대신 외부 전원을 사용하므로 전원 관리가 용이하며, 필요시 리셋 버튼을 통해 시스템을 재시작할 수 있습니다.

<img src="res/auto_ctrl.png" width=480px>

다음은 Auto 제어기에서 IoT 모트를 제외한 추가 구성입니다.

- IoT 모트의 IO 라인과 전원으로 구성된 디지털 IO 터미널 블록 제공
- 전원을 사용하는 ON-OFF 형태의 외부 장치(조명, 환기팬 등)를 연결할 수 있도록 공용 접점(Common)과 A접점(normmal open)으로 구성된 3개 채널 릴레이 터미널 블록 제공
- PWM 컨트롤러에 연결하여 최대 2kHz 주파수의 12V PWM 신호를 출력할 수 있는 4개 채널 PWM 터미널 블록 제공
- 12V DC 전원으로 운영

**터미널 블록**  
단자대 또는 단자판으로도 불리는 터미널 블록은 전기 회로에서 전선들을 연결하기 위한 모듈식 연결 장치입니다. 간단히 말해, 여러 전선을 안전하고 깔끔하게 연결할 수 있도록 해주는 부품입니다. 특히 산업 현장이나 제어 패널 등에서 배선을 정리하고 유지 보수를 용이하게 하기 위해 널리 사용됩니다. 

<img src="res/term_block.png" width=20%>

터미널 블록은 크게 다음과 같은 부분으로 구성됩니다.

- 절연체 (Insulating Body/Housing): 플라스틱(나일론, 폴리카보네이트 등) 또는 세라믹과 같은 절연 재료로 만들어진 몸체. 전기적 안전을 확보하고 단자들을 고정하는 역할 함
- 도체 (Conductor/Terminal): 금속(구리, 황동 등)으로 만들어진 부분으로, 전선과 연결되어 전류 전달
- 클램핑 부품 (Clamping Mechanism): 전선을 도체에 단단히 고정하는 부분. 나사, 스프링, 레버 등의 형태로 제공

**Auto 제어기 터미널 구성**  
Auto 제어기에는 PCB에 견고하게 고정된 나사식 터미널 블록이 장착되어 있습니다. 이 터미널 블록은 전선과 제어기 간의 안정적인 연결을 제공합니다. 전선을 연결할 때는 먼저 전선의 피복을 적절히 벗긴 후, 각 단자에 삽입합니다. 이후 일자 드라이버를 사용하여 단자의 나사를 시계 방향으로 돌려 조여 전선을 단단히 고정합니다.

Auto 제어기의 PWM 채널, 릴레이 채널, 그리고 사용자가 용도에 맞게 설정할 수 있는 디지털 IO 핀들이 터미널 블록을 통해 외부로 연결됩니다. 따라서 사용자는 터미널 블록의 각 단자에 필요한 전선을 연결함으로써 다양한 외부 장치와 편리하게 연결하고 제어할 수 있습니다.

<img src="res/auto_term_block.png" width=640px>  

디지털 IO 터미널 블록의 단자 구성은 다음과 같습니다.

- P18 단자: 내부에 전압 분배 저항이 연결되어 있어, 12V Active Hight 신호(입력이 없으면 LOW, 입력이 있으면 HIGH)를 출력하는 입력 장치 연결
- P18 단자: 내부에 풀업(Pull-Up) 저항이 연결되어 있어, Active Low 신호(입력이 없으면 HIGH, 입력이 있으면 LOW)를 출력하는 입력 장치 연결
- P8, P23 단자: 3V3에서 동작하는 입출력 장치 연결
  - 스위치의 2가닥 제어선 중 한쪽을 3V3 전원 단자에 연결하고, 다른 한쪽을 P8 또는 P23 단자에 연결하면 스위치를 누를 때마다 P8 또는 P23은 HIGH 레벨이 됨
- 3V3, 5V, 12V, GND으로 구성된 전원 단자도 함께 제공함
  - 전원선을 잘못 연결할 경우 **장비가 파손될 수 있으므로** 각별히 주의 

다음은 릴레이 터미널 블록 단자 구성입니다.

- 2.54mm 2핀 점퍼 쇼트 커넥터를 통해 해당 채널의 공용 접점 단자(이하 C 단자)에 내부 전원 연결 설정
  - 12V 또는 5V 전원을 공급하거나 공급하지 않음
- 제품 출고 시 1번 채널의 C 단자는 전원에 연결되어 있지 않지만, **2번과 3번 채널의 C 단자는 내부적으로 12V 전원이 연결되어 있음**

다음은 PWMM 터미널 블록의 단자 구성입니다.

- 2.54mm 2핀 점퍼 쇼트 커넥터를 통해 모든 PWM 채널의 최대 전압 선택
  - 12V 또는 5V 출력 전원 중 선택
- 제품 출고 시 최대 출력 전압은 12V
- 12V 전원 및 GND 단자도 함께 제공함


### Auto 제어기용 주변장치
XNode Home에는 가정이나 빌딩, 공장 자동화에 사용되는 환기팬이나 조명, 도어락, 가스 밸브 차단기, 가스 누설 감지기 등이 포함되어 있으며, 이들은 목적에 따라 Auto 제어기의 릴레이나 PWM 컨트롤러, IO 포트에 대응하는 터미널 단자에 연결해 사용합니다.

| 장치명 | 이미지 | 핵심 구성 및 특징 | 배선 및 제어 방법 |
| :---: | :---: | :--- | :--- |
| **환기팬** | <img src="res/auto_fan.png" width="100"> | 단방향으로 회전하는 12V DC 모터 내장 | • **검은색 선**: GND 단자 연결<br>• **빨간색 선 (ON-OFF 제어)**: **릴레이 2번 또는 3번 채널 NO 단자** 연결<br>• **빨간색 선 (가변 속도 제어)**: PWM 채널 단자 연결 |
| **조명** | <img src="res/auto_lamp.png" width="100"> | 고휘도 LED로 구성 | • **검은색 선**: GND 단자 연결<br>• **빨간색 선 (ON-OFF 제어)**: **릴레이 2번 또는 3번 채널 NO 단자** 연결<br>• **빨간색 선 (가변 밝기 제어)**: PWM 채널 단자 연결 |
| **도어락** | <img src="res/auto_doorlock.png" width="120"> | 내부 장치는 모터, 구동부, 잠금쇠, 제어 회로, 수동 개폐 장치로 구성 | • 내부 장치에 건전지 장착<br>• **2가닥 신호선**: 각각 **릴레이 1번 채널 C 단자와 NO 단자**에 연결 |
| **가스 밸브 차단기** | <img src="res/auto_gas_breaker.png" width="80"> | 가스 누출 및 부주의로 인한 화재·폭발 예방용 자동 안전 차단 장치. 양방향 회전 12V DC 모터와 고토크 기어 장착 | • **검은색 선 / 빨간색 선**: 각각 **PWM 채널 2개 단자**에 연결하여 양방향 제어 |
| **가스 누설 감지기** | <img src="res/auto_gas_detector.png" width="80"> | 가스 노출 시 전기적 특성(전도도·저항)이 변하는 내장 센서로 공기 중 가스 농도를 실시간 감지해 경보 발생 및 신호 전송 | • 가스 누출 감지 시 신호선으로 **12V DC High 신호 출력 (ActiveHigh)**<br>• **신호선**: IO 터미널의 **P18 등 디지털 입력 단자**에 연결 |

### 엣지 게이트웨이
엣지 게이트웨이는 Zigbee 기반의 IoT 기기(예: IoT 모트, Auto 제어기)와 인터넷 간의 통신을 중계하는 역할을 하는 소형 컴퓨터입니다. Wi-Fi 또는 이더넷 연결을 통해 인터넷에 접속하며, 여러 대의 IoT 기기를 동시에 관리할 수 있습니다.  

NVIDA의 Jetson nano 플랫폼에서 Ubuntu 리눅스로 운영되며, 오픈 MQTT(Message Queuing Telemetry Transport) 브로커인 모스키토(Mosquitto)가 내장되어 있습니다. 

<img src="res/edge.png" width=420px>

### 전원 공급기
전원 공급기는 12V DC 입력을 받아 최대 3개의 12V DC 출력으로 분배합니다. 이를 통해 여러 대의 Auto 제어기 및 엣지 게이트웨이에 안정적인 전원 공급이 가능합니다. 또한, Auto 제어기와 동일하게 IoT 모트와 터미널 IO 블록을 내장하고 있어 필요에 따라 주변 장치를 추가로 연결할 수 있습니다.  

전원 공급기에 포함된 2x16 캐릭터 LCD에는 실시간으로 현재 전력 공급 상태를 표시합니다.

<img src="res/power_ctrl.png" width=420px>

### USB 허브 
USB 허브는 여러 대의 IoT 모트와 Auto 제어기를 하나의 PC에 연결하여 다중 장치 통신 환경을 구축하는 데 사용됩니다. PC는 USB를 통해 연결된 IoT 모트를 COM 포트(가장 시리얼 포트)로 인식하며, 각 COM 포트 번호를 통해 장치를 구분합니다.

<img src="res/usb_hub.png" width=240px>

## 실습 환경
본 문서에서는 IoT 모트와 IoT 모트가 내장된 Auto 제어기를 '실습 장비'로 통칭합니다. 실습을 시작하려면 실습 장비에 전원을 공급한 후 PC와 USB 케이블로 연결해야 합니다. 연결이 완료되면 PC는 실습 장비와의 통신을 위한 가상 시리얼 포트를 자동으로 생성합니다. 이후, 실습 장비에서 실행될 MicroPython 코드와 PC에서 실행되며 실습 장비와 시리얼 통신으로 협업하는 파이썬 코드를 작성해야 합니다. 이 두 가지 코드는 VSCode 통합 개발환경에서 작성되고, 실습 장비에 MicroPython 코드를 배포하고 실행할 때는 replx-agent와 replx(CLI) 또는 `replx MicroPython`(GUI)을 사용합니다.

다음은 전체 실습 환경에 대한 전체 구조입니다. 개발 주체인 PC는 크로스플랫폼(윈도우, 리눅스, macOS)을 지원하고 pyside6, pyserial 등은 PC용 전용 라이브러리입니다. 실습 장비인 IoT Mote의 xnode는 실습 장비 전용 라이브러리이며, 인터넷 원격 제어를 위해 메시지 서버의 일종인 MQTT Broker를 사용합니다.

<img src="res/lect_env.png" width=1024px>  

### PC에 실습 장비 연결
IoT 모트는 내장 배터리를 통해 전원 스위치를 켜는 즉시 사용할 수 있으며, PC와 USB 케이블로 연결하면 자동으로 충전됩니다. 반면 Auto 제어기에 포함된 IoT 모트는 배터리 없이 외부 전원을 연결하여 작동하며, 따라서 전원 스위치가 없습니다. 

실습 장비와 PC를 연결하기 위해 제공되는 USB 케이블의 PC 연결 부분은 USB Type A 커넥터 형태입니다. 만약 사용자의 PC에 USB Type A 포트가 없고 Type C 포트만 있다면, 별도로 **Type C to A 변환 젠더**를 준비하여 연결해야 합니다.

**IoT 모트**

<img src="res/iot_mote_simple.png" width=240px>

이동형인 IoT 모트와 PC 사이 연결 절차는 다음과 같습니다.

1. Power Switch를 ON 쪽으로 욺기면, Power LED가 켜집니다.

2. 제공된 USB 케이블로 IoT 모트(Micro USB Type B)와 PC(USB Type A)를 연결합니다. 배터리 잔량이 부족할 경우 Charge LED가 점등되면서 충전이 시작됩니다.

3. PC에서 가상 시리얼 포트가 생성되었는지 확인합니다.
   1. 윈도우: 장치 관리자 > 포트(COM & LPT) > USB Serial Port(COM*)
   2. 리눅스: 터미널 > ls /dev/ttyUSB* 또는 ls /dev/ttyACM*
   3. macOS: 터미널 > ls /dev/cu.*

<img src="res/iot_mote_connect.png" width=800px>  


#### Auto 제어기

고정형인 Auto 제어기와 PC 사이 연결 절차는 전원 어탭터 연결을 제외하면 IoT 모트와 같습니다.

1. 제공되는 12V DC 전원 어댑터를 실습 장비의 전원 포트에 연결합니다. 

2. 제공된 USB 케이블로 IoT 모트(Micro USB Type B)와 PC(USB Type A)를 연결합니다.

3. IoT 모트처럼 PC에서 가상 시리얼 포트가 생성되었는지 확인합니다.

<img src="res/auto_ctrl_connect.png" width=800px>  


#### USB 허브

여러 대의 실습 장비를 PC의 USB 포트에 직접 연결하는 대신, 제공된 USB 허브를 이용하여 한 번에 연결할 수 있습니다. 또한 여러 대의 IoT 모트를 동시에 충전하는 용도로도 사용합니다.

1. 5V USB 허브용 전원 어댑터를 USB 허브에 연결합니다.

2. 제공되는 USB 허브 전용 케이블로 USB 허브(Micro USB 3.0 Type B)와 PC(USB 3.0 Type A)를 연결합니다.

3. 실습 장비를 PC 대신 USB 허브 포트(USB Type A) 중 하나에 연결합니다.

4. PC에서 가상 시리얼 포트가 생성되었는지 확인하는데, 여러 개를 연결할 때는 각 실습 장비를 구분하기 위해 한 번에 하나씩 연결하면서 할당된 시리얼 포트를 확인해야 합니다.

#### 전원 공급기

여러 대의 Auto 제어기를 운용할 때는 전용 전원 공급기와 전원 케이블을 사용하면 각각의 전원 어댑터 사용에 따른 번거로움을 줄일 수 있습니다.

1. 제공되는 12V DC 전원 어댑터를 전원 공급기의 입력 포트에 연결합니다.

2. 별도 전원 케이블을 이용해 전원 공급기의 출력과 실습 장비의 전원 포트를 연결합니다.

<img src="res/total_connect.png" width=800px>  

### 개발 툴 설치
VSCode, VSCode용 파이썬 확장, 파이썬 인터프리터가 설치된 PC 환경에서 replx와 VSCode용 `replx MicroPython` 확장을 설치하여 MicroPython 개발 환경으로 확장합니다.

#### VSCode와 파이썬 개발환경

아래 링크에서 운영체제에 맞는 CodeNix 최신 버전을 다운로드하여 실행하면 실습 환경이 자동으로 구성됩니다. 이 과정에서 VS Code, Nerd Fonts, uv 및 Python 3, PowerShell 7(Windows) 또는 zsh(Linux·macOS), Oh My Posh, 각종 확장 프로그램과 설정 파일을 각 배포처에서 병렬로 내려받아 설치합니다.

> https://github.com/PlanXLab/CodeNix/releases/latest

1. 다운로드한 CodeNix_<platform> 파일을 실행합니다.
2. 설치 폴더 경로(예: Windows는 C:\VSCode, Linux·macOS는 ~/VSCode 등)와 파이썬 버전(예: 3.14)을 입력한 뒤 Install을 선택합니다.
3. 설치가 완료되면 시작 메뉴나 앱 런처에 등록된 VSCode (Portable)을 선택해 VS Code를 실행합니다.

CodeNix로 구축한 파이썬 개발 환경은 uv로 관리됩니다. 전역 가상 환경을 다루기 위해 uv pip를 감싼(래핑한) pip 명령어가 기본 제공되므로, 이를 이용해 필요한 파이썬 패키지를 설치하면 됩니다.

#### replx-agent

replx-agent는 MicroPython 기반 MCU 임베디드 개발 작업을 수행하는 에이전트 서버로 보드 초기화와 코드 실행, 파일 업로드 등을 `replx MicroPython`과 같은 클라이언트와 협업해 처리합니다. 크로스 플랫폼을 지원하는 파이썬 패키지로, PyPI(pypi.org)에서 설치할 수 있습니다. 

```sh
pip install replx-agent
```

#### replx MicroPython

`replx MicroPython`는 VS Code 확장의 일종으로 replx-agent를 통해 MicroPython 보드를 탐색·연결하며, 보드 파일 관리와 하드웨어 주변장치 제어를 지원합니다. 또한 # %% 주석으로 나뉜 .py 파일의 각 영역이나 .ipynb 노트북의 개별 셀을 실습 장비에서 바로 실행할 수 있습니다.

1. VSCode 사이드바의 Extensions (Ctrl+Shift+X) 에서 "replx MicroPython"을 검색해 설치합니다.
2. VSCode 사이드바에 생성된 `replx MicroPython`을 선택해 필요한 작업을 수행합니다.

<img src="res/replx_micropython.png" width=1024px>  

## 시작하기
실습 장비가 PC에 연결된 상태에서 VSCode를 실행한 후 `replx MicroPython` 확장을 이용해 실습을 진행합니다.

1. VSCode를 실행한 사이트 바에서 `replx MicroPython`을 선택합니다.
</br>
2. PC에 연결된 실습 장비의 시리얼 포트를 빠르게 검사(scan)합니다. 
   ```sh
   Board > Scan & Setup > Scan
   ```

   > scan 동작은 운영체제에서 관리하는 시리얼 포트를 통해 MicroPython 인터프리터가 실행 중인 장치를 감지하고, 해당 장치의 시리얼 포트 번호를 출력합니다. 여기서 파악한 시리얼 포트는 제어 명령을 수행할 대상을 구분하는데 사용됩니다.
   >
   >   ```text
   >   PORT    DEF    VER        CORE         DEIVCE
   >   COM8           1.20.0     EFR32MG      xbee3
   >   ```

3. 전용 라이브러리와 MicroPython 인터페이스/스텁(Stub) 파일을 다운로드합니다. 스텁 파일이 있으면 편집창에서 MicroPython 코드를 작성할 때 코드 자동완성 및 도움말을 제공 받을 수 있습니다.
   ```sh
   Board > Packages > Download
   ```

4. VSCode의 메뉴에서 'File > Open Folder..'를 통해 작업 폴더(이하 작업 공간)를 선택합니다. 이 과정에서 새로운 폴더를 만들어 선택할 수도 있습니다. 폴더가 열리면, 다음 방법 중 하나로 이를 MicroPython 작업 공간으로 설정합니다. 

   ```sh 
   Board > Scan & Setup > Setup
   ```

5. 실습 장비 내부 저장소(플래시 메모리 파일 시스템)의 파일 목록은 다음 방법 중 하나로 확인합니다.
   ```sh
   GUI : Device Files
   ```

6. 필요에 따라 실습 장비를 포맷하고 전용 라이브러리를 다시 설치할 수 있습니다. 실습 장비는 공장 출하 시 이미 해당 작업이 완료된 상태이지만, 실습 과정에서 내부 저장소가 손상되었거나 새로 배포된 라이브러리를 적용하고 싶을 때 사용합니다.
   ```sh
   Board > Packages > Initialization
   ```

### 첫 번째 MicroPython 프로그램
계산 식을 입력하면 결과를 반환하는 간단한 스크립트 코드를 VSCode 편집창에서 작성한 후 실습 장비에서 실행해 봅니다.

1. MicroPython 작업 공간에서 simple_express.py란 이름으로 새 파일을 만든 후 다음과 같이 코드를 작성합니다.
 
   ```python
   # --- [준비 단계 (setup)] ---
   print("Start Program...")
   
   try:
       # --- [반복 단계 (loop)] ---
       while True:
           exp = input("> ")    # 시리얼 수신 대기 및 수신
           try:
               ret = eval(exp)  # 파이썬 수식 문자열 실행
               print(ret)       # 시리얼 송신
           except:
               print("Syntax Error")
   except KeyboardInterrupt:    # try 블록에서 키보드 인터럽트(ctrl+C) 예외 발생
       print("Abort requested.")
   finally:                     # try 블록에서 예외 발생 여부와 상관없이 항상 실행
       # --- [정리 단계 (cleanup)] ---
       print("Terminating program...")
  ```

2. 편집창 상단에 위치한 제목 표시줄 액션(Editor Title Actions / Editor Title Menu)의 실행 서브메뉴(▶)에서 `Run MicroPython File`을 선택하면 simple_express.py 파일이 실습 장비에서 실행됩니다.

   ```sh
   실행 서브메뉴 > Run MicroPython File
   ```

   > MicroPython 파일 실행 시 PC와 실습 장비의 표준 입출력 스트림이 시리얼 통신으로 연결됩니다. 이를 통해 PC의 키보드 입력은 장비의 input()으로 전달되고, 장비의 print() 출력은 PC로 전송되어 실시간으로 상호 작용할 수 있습니다.
   > 
   > ```text
   > Start...
   > > 3+4*5
   > 23
   > ```

3. 실행을 강제 종료하려면 \<Ctrl>c를 누릅니다.

### 두 번째 MicroPython 프로그램
이 번에는 실습 장비의 LED(IoT Mote의 User LED)를 주기적으로 깜빡이는 프로그램을 작성한 후 코드 셀 구분자를 이용해 블록(셀) 단위로 실행해 봅니다. 이렇게 하면 초기화 시간을 아끼고, 하드웨어 반응이나 오류를 단계별로 즉시 확인하며 빠르게 개발할 수 있다는 장점이 있습니다. 특히 MicroPython 같은 임베디드 실습 환경에서는 물리적인 장치의 상태를 눈으로 보며 테스트해야 하므로 효율 차이가 더욱 크게 나타납니다. 

1. blink_led.py란 이름으로 새 파일을 만든 후 다음과 같이 코드를 작성합니다.  
   ```python
   # %%
   import machine 
   import time 
   
   # %%
   # LED가 연결된 핀 설정 (출력 모드, 초기 상태=1)
   led = machine.Pin('D9', machine.Pin.OUT, value=1) 
   
   # %%
   print("Start Program...")
   
   # %%      
   led.value(0) # 출력 상태 변경
   
   # %%
   led.value(1)
   
   # %%
   while True:
       led.value(0)
       time.sleep_ms(100) # 100ms (0.1초) 대기
       led.value(1)
       time.sleep_ms(100)
   ```

   > `# %%`는 일반 파이썬 스크립트를 주피터 노트북(Jupyter Notebook)처럼 코드 블록(셀) 단위로 나누어 부분 실행할 수 있게 해주는 코드 셀 구분자(Code Cell Marker)입니다. 파이썬 인터프리터 입장에서는 #으로 시작하는 평범한 주석이므로 전체 파일을 실행할 때 아무런 영향을 주지 않지만, VS Code 편집기는 이를 특별한 경계선으로 인식해 대화형 실행 버튼을 활성화합니다.</br>
   > <img src="res/code_cell_marker.png" width=480px>  

2. 첫 번째부터 세 번째 코드 블록까지 차례로 각 코드 블록 상단의 `Run MicroPython Cell`를 눌러 실행합니다. 코드 블록이 실행될 때마다 터미널 창 대신 Output 창에 결과가 표시됩니다.

   > ```text
   > === Cell #1 (blink_led.py) ===
   > 
   > [Done in 0.06s]
   > 
   > === Cell #2 (blink_led.py) ===
   > 
   > [Done in 0.06s]
   > 
   > === Cell #3 (blink_led.py) ===
   > Start Program...
   > 
   > [Done in 0.06s]
   > ```


3. 네 번째 블록을 실행하면 LED가 켜지고, 다섯번째 블록은 꺼집니다. 이 블록들을 반복해 실행해 봅니다.

4. 마지막 코드 블록은 while 무한 루프입니다. 마지막 블록을 실행하면 실습 장비의 LED가 반복적으로 깜빡입니다. 

5. 편집창 오른쪽 상단의 `Stop MicroPython Execution / Interrupt Board` 버튼을 눌러 실행을 강제 종료합니다. 


### 실습 장비에서 직접 실행
앞서 소개한 실행 방법은 PC에 존재하는 MicroPython 파일을 실습 장비의 임시 메모리(RAM)으로 복사한 후 실행합니다. 따라서 새로운 파일을 실행하거나 실습 장비를 리셋하면 메모리에 저장된 내용도 함께 사라집니다.

하지만 MicroPython 파일을 실습 장비의 내부 저장소에 복사해 두면 PC 없이 장비 단독으로 전원을 켜자마자 코드를 자동 실행(파일 이름이 boot.py 또는 main.py)할 수 있고, 여러 모듈 파일과 설정 데이터를 영구적으로 보관 및 참조할 수 있습니다.

1. 앞서 작성한 blink_led.py를 다음과 같이 실습 장비의 내부 저장소로 복사합니다. 
   ```sh
   Device Files > `/`에서 마우스 오른쪽 버튼 클릭(이하 컨텍스트 메뉴) 후 Upload File... > blink_led.py 
   ```

2. 실습 장비로 업로드한 파일을 더블클릭하면 편집도 가능합니다. 수정 후 편집 창을 닫으면 자동으로 저장됩니다.
   ```sh
   Device Files > /blink_led.py > 더블클릭
   ```

   ```python
   import machine 
   import time 
   
   led = machine.Pin('D9', machine.Pin.OUT, value=1)
   
   print("Start Program...")
   
   while True:
       led.value(0)
       time.sleep_ms(100)
       led.value(1)
       time.sleep_ms(100)
   ```

3. 실습 장비에 위치한 .py는 컨텍스트 메뉴의 `Run on Board` 통해 직접 실행할 수 있는데, 강제 종료는 상태 블록의 `Stop Running Cell` 버튼입니다.
   ```sh
   Device Files > /blink_led.py > 컨텍스트 메뉴::Run on Board
   ```
   > <img src="res/board_py_run.png" width=320px>  

4. 컨텍스트 메뉴의 `Rename... (F2)`로 '/blink_led.py'를 '/main.py'로 이름을 변경합니다.
   ```sh
   Device Files > /blink_led.py > 컨텍스트 메뉴 > Rename... > /main.py
   ```

5. 실습 장비의 RESET 버튼을 누르거나, 전원 스위치를 OFF한 후 다시 ON하면 '/main.py'가 자동 실행되어 LED가 깜빡입니다.
</br>

6. 컨텍스트 메뉴의 `Delete (DEL)`로 '/main.py'를 삭제합니다. 단, 실행 중인 파일을 삭제할 때는 약간의 지연이 발생합니다. 
   ```sh
   Device Files > /main.py > 컨텍스트 메뉴 > Delete
   ```
