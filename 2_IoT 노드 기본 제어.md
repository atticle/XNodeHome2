# IoT 노드 기본 제어
IoT 노드(IoT Node)는 사물인터넷 네트워크의 가장 끝단에서 현실 세계의 데이터를 수집하거나 물리적인 장치를 직접 제어하는 독립된 개별 단말 장치를 뜻합니다. 앞서 XNodeHome 실습 환경에서 소개한 IoT 모트와 IoT 모트가 내장된 Auto 제어기가 바로 이 IoT 노드의 대표적인 실물 사례입니다.

하나의 하드웨어가 온전한 IoT 노드로 동작하려면 보통 다음 네 가지 부품이 작은 보드 안에 결합되어 있는데, IoT 노드의 일종인 IoT 모트의 구성과 일치합니다.

- 센서 및 액추에이터: 온도/습도/조도 센서처럼 주변 환경을 측정하거나, LED/모터/릴레이처럼 물리적인 동작을 수행합니다
- 마이크로컨트롤러(MCU): 센서 값을 읽고 마이크로파이썬이나 C 코드 같은 제어 로직을 실행하는 작은 두뇌입니다.
- 통신 모듈: 지그비(Zigbee), 블루투스, Wi-Fi, LoRa 등을 통해 수집한 데이터를 외부로 보내고 제어 명령을 받습니다
- 전원 공급부: 배터리, USB, 또는 상시 전원 회로를 통해 노드가 멈추지 않고 동작하도록 전력을 공급합니다.

이번 단원에서는 IoT 모트 자체의 기능만 집중적으로 살펴보고, Auto 제어기는 뒤이어 나오는 '스마트 홈 제어' 단원에서 자세히 다룹니다.

## 사용자 스니펫
VS Code에서 자주 쓰는 코드 틀을 등록해 단축어로 불러오는 기능은 사용자 코드 조각(User Snippets)이라고 부릅니다. python.json 설정 파일에 JSON 형식으로 코드를 한 번만 등록해 두면 파이썬 파일에서 단축어 입력만으로 전체 틀을 즉시 완성할 수 있습니다.

### 스니펫 등록

1. Ctrl + Shift + P (macOS는 Cmd + Shift + P)를 눌러 명령 팔레트를 엽니다.
</br>

2. 메뉴 검색 입력창에 snippets를 치고 Snippets: Configure Snippets (한국어판은 코드 조각: 사용자 코드 조각 구성)를 선택합니다.
</br>

3. 언어 선택 목록에 python을 입력하고 엔터를 치면 python.json 파일이 열립니다. 
</br>

4. 열린 python.json 파일의 기존 내용을 지우고 아래 JSON 코드를 그대로 복사해 붙여넣은 뒤 저장(Ctrl + S)합니다. 코드 안의 큰따옴표(")는 JSON 문법 규칙에 맞춰 \" 형태로 변환되어 있습니다.

    ```json
    {
        "XNode Arduino Pattern": {
            "prefix": "xloop",
            "body": [
                "import time",
                "import xnode",
                "",
                "${1:led} = xnode.${2:Led}()",
                "",
                "def setup():",
                "    print(\"Start...\")",
                "",
                "def loop():",
                "    ${0:pass}",
                "    return True",
                "",
                "def cleanup():",
                "    print(\"Cleaning up...\")",
                "",
                "if __name__ == \"__main__\":",
                "    try:",
                "        setup()",
                "        while loop() is not False:",
                "            pass",
                "    except KeyboardInterrupt:",
                "        print(\"Abort requested.\")",
                "    except Exception as e:",
                "        print(\"Error occurred:\", e)",
                "    finally:",
                "        cleanup()"
            ],
            "description": "XNode 마이크로파이썬 아두이노 스타일 기본 템플릿"
        }
    }

    ```
    > - prefix 속성: 에디터에서 이 템플릿을 불러올 때 입력할 단축어입니다. 여기서는 xloop로 지정했습니다. 원하는 단어로 자유롭게 바꿔도 됩니다.
    > - ${1:led}: xloop 실행 직후 변수 이름 자리에 led가 선택된 상태로 커서가 놓입니다. 그대로 쓰려면 바로 Tab을 누르고, 바꾸려면 새 이름을 입력한 뒤 Tab을 누릅니다.
    > - ${2:Led}: 다음으로 xnode. 뒤의 클래스 이름 자리(Led)로 커서가 이동합니다. 원하는 모듈명을 입력하고 다시 Tab을 누릅니다.
    > - ${0:pass}: 마지막으로 loop() 안의 pass로 커서가 내려오며 스니펫 입력 모드가 종료되어 바로 본문 코드를 작성할 수 있습니다.

### 파이썬 파일에서 스니펫 호출

1. 새 파일을 만들고 확장자를 .py로 저장해 VS Code가 파이썬 파일임을 인식하게 합니다.
</br>

2. 빈 화면에 xloop를 입력하면 자동 완성 목록이 뜹니다. 이때 Tab 키나 Enter 키를 누르면 전체 코드가 한 번에 삽입됩니다.


## LED 켜고 끄기
실습 장비에 있는 1개의 사용자 LED를 Led 클래스로 제어해 봅니다. 이 클래스는 앞서 살펴본 machine.Pin('D9', machine.Pin.OUT)을 내부적으로 감싸서 동작합니다. 하드웨어 특성상 반대였던 신호를 뒤집어 처리해 주므로, 직관적으로 1(HIGH)을 켜짐(ON), 0(LOW)을 꺼짐(OFF) 상태로 다룰 수 있습니다.

- on(): LED 켜기
- off(): LED 크기
- toggle(): LED의 현재 상태 반전. 켜져 있으면 끄고, 꺼져 있으면 켬
- value(n=None): 인자 없이 호출하면 현재 상태(0 또는 1) 반환. n=1을 넣으면 on(), n=0을 넣으면 off()와 같게 동작

**led.py**
```python
# led.py
import time 
import xnode

led = xnode.Led()  # Led 객체 생성

def setup():
    print("Start...")

def loop():
    led.on()
    print("LED Status: ", led.value())
    time.sleep_ms(800)
    led.off()
    print("LED Status: ", led.value())
    time.sleep_ms(200)
    return True

def cleanup():
    led.off()
    print("Cleaning up...")

if __name__ == "__main__":
    try:
        setup()                     # 루트 전에 한 번 실행
        while loop() is not False:  # 반환값이 True인 동안 반복 실행
            pass
    except KeyboardInterrupt:       
        print("Abort requested.")
    except Exception as e:          # try 블록에서 다른 예외 발생
        print("Error occurred:", e)
    finally:                        
        cleanup()                   # 루프 종료 후 한 번 실행
```

코드를 실행하면 먼저 Start...가 출력된 뒤, 사용자 LED가 0.8초 동안 켜지고 0.2초 동안 꺼지는 비대칭 깜빡임을 1초 주기로 반복합니다. 이때 터미널 창에는 led.value()로 읽어온 현재 상태값인 1(켜짐)과 0(꺼짐)이 번갈아 나타납니다.


## 공급 전원 전압 읽기 
IoT 모트의 전원 공급 상태는 운영 환경에 따라 다음 세 가지로 나뉩니다. Auto 제어기에 장착되어 동작할 때는 상시 전원인 5V가 공급됩니다. 모트를 단독으로 운영하더라도 USB 케이블이 연결된 상태에서는 약 4.2V가 공급되며, 순수하게 배터리만으로 동작할 때는 최대 3.3V가 공급됩니다.

현재 공급되는 전원 전압을 확인할 때는 SupplyVoltage 클래스를 사용합니다.

- read(): 공급 전원 전압 읽기. 단위는 볼트(volt)
 
**supply_volt.py**
```python
# supply_volt.py
import time
import xnode

sv = xnode.SupplyVoltage()

def setup():
    print("Start...")

def loop():
    volt = sv.read()
    print("Supply voltage: ", volt, "V")
    time.sleep(1) # 1000ms
    return True

def cleanup():
    print("Cleaning up...")

if __name__ == "__main__":
    try:
        setup()
        while loop() is not False:
            pass
    except KeyboardInterrupt:
        print("Abort requested.")
    except Exception as e:
        print("Error occurred:", e)
    finally:
        cleanup()
```

측정된 전압 값을 보면 현재 IoT 모트의 전원 상태를 바로 파악할 수 있습니다. 약 5.0V가 출력되면 Auto 제어기에 장착되어 동작 중인 상태이고, 약 4.2V가 출력되면 모트를 단독으로 운영하면서 USB 케이블을 연결한 상태입니다. 순수 배터리 구동 상태인 3.3V 이하의 전압을 확인하려면 USB 케이블을 분리해야 하므로, 2대의 IoT 모트를 이용한 지그비(Zigbee) 무선 통신 환경이 필요합니다.

## 조도 센서값 읽기
조도 센서(BH1750)는 스마트폰에 들어 있는 것과 비슷한 부품으로 주변의 밝기를 감지하며, Illuminance 클래스를 사용해 이 값을 읽어올 수 있습니다.

- mode 상수

- Illuminance(mode=CONT_HIGH_RES, mtreg=69, retries=2): 객체 생성. 내부에서 init() 호출
  - mode: 측정 해상도와 측정 대기 시간
    - CONT_HIGH_RES: 1 lx 해상도, 최대 180ms (기본값)
    - CONT_HIGH_RES_2: 0.5 lx 해상도, 최대 180ms
    - CONT_LOW_RES: 4 lx 해상도, 최대 24ms
  - mtreg: 센서가 빛을 받아들이는 시간(노출 시간). 31 \~ 254. 기본값은 69
  - retries: 측정 오류 발생 시 재시도 횟수. 기본값은 2회
- init(mode=None, mtreg=None): 센서 전원을 인가하고 데이터 레지스터를 초기화한 뒤 측정을 시작. 절전 상태를 해제할 때 호출 필요
- deinit(): 센서를 초절전(Power Down) 상태로 전환하여 전력 소모 최소화
- set_mtreg(mtreg): 감도 레지스터 설정을 위한 케이스 광학 창 투과율 보정
- read(): 주변 빛의 밝기를 읽어 반환. 단위는 룩스(lux)

mtreg는 센서가 빛을 받아들이는 시간(노출 시간)을 조절해 측정 감도와 범위를 바꿉니다. 어두운 곳을 찍을 때 셔터를 오래 열어두고, 밝은 낮에는 짧게 열어두는 셔터 스피드 조절과 완전히 같은 원리입니다. 기본값은 69이고 31부터 254까지 정수로 설정할 수 있습니다.

- 케이스(광학 창) 투과율 보정: 산업 현장에서는 먼지나 습기를 막기 위해 센서를 반투명 아크릴이나 어두운 보호 케이스 안에 넣습니다. 만약 케이스가 빛을 50%만 통과시킨다면 mtreg를 기본값(69)의 2배인 138로 높여 손실된 빛만큼 더 오래 받아들이게 보정합니다.
- 초저조도 정밀 측정: 아주 어두운 실내나 야간 환경에서 mtreg를 최댓값인 254로 올리면, 센서가 빛을 약 3.7배 더 오래 모아 0.11 lux 수준의 미세한 밝기 변화까지 정밀하게 구분해 냅니다.
- 강한 직사광선 포화(Saturation) 방지: 한낮의 야외처럼 빛이 너무 강하면 기본 설정에서는 측정 한계(약 54,612 lux)를 넘어 값이 최대치에 고정됩니다. 이때 mtreg를 최솟값인 31로 낮추면 노출 시간이 줄어들어 최대 100,000 lux 이상의 강한 햇빛도 거뜬히 측정할 수 있습니다.

```python
import xnode

illum = xnode.Illuminance()

# 기본 상태 (개방된 일반 실내: mtreg = 69)
print("기본 측정:", illum.read(), "lux")

# 어두운 케이스에 넣었을 때 (빛 투과율이 50%인 아크릴 창 보정)
# 공식: 새 mtreg = int(69 / 투과율) -> int(69 / 0.5) = 138
illum.set_mtreg(138)
print("케이스 보정 측정:", illum.read(), "lux")

# 한낮 야외 직사광선 측정 (측정 한계를 약 12만 lux까지 확장)
illum.set_mtreg(31)
print("야외 강광 측정:", illum.read(), "lux")

# 아주 어두운 곳에서 미세한 빛 감지 (0.5 lx 모드 + 최대 감도 조합)
illum.init(mode=xnode.Illuminance.CONT_HIGH_RES_2, mtreg=254)
print("초저조도 정밀 측정:", illum.read(digits=2), "lux")

# 기본값으로 복귀 (인자 없이 호출하면 기본값 69로 초기화)
illum.set_mtreg()
```

**illuminance.py**
```python
# illuminance.py
import time
import xnode

INSIDE_CASE = True
illum = xnode.Illuminance()  # 생성 시 내부적으로 init() 자동 실행됨

def setup():
    if INSIDE_CASE:
        illum.set_mtreg(81)  # IoT 모트 독립형
    print("Start...")

def loop():
    val = illum.read()
    print("Illuminance: ", val,  "lux")
    
    time.sleep_ms(500)
    return True

def cleanup():
    illum.deinit()           # 절전 모드로 전환
    print("Cleaning up...") 

if __name__ == "__main__":
    try:
        setup()
        while loop() is not False:
            pass
    except KeyboardInterrupt:
        print("Abort requested.")
    except Exception as e:
        print("Error occurred:", e)
    finally:
        cleanup()
```

IoT 모트의 조도 센서 부분을 손으로 가리면 측정값이 줄어들고, 주변이 밝을수록 값이 커집니다. 일반적인 강의실이나 사무실 책상 위에서는 KS A 3011 기준에 따라 보통 300~600 lux 내외가 측정됩니다.

> **공간 용도와 작업의 정밀도에 따라 요구되는 적정 룩스(lux, 기호 lx) 값**
> 체계적으로 정해져 있는데, 국내에는 한국산업표준인 KS A 3011(조도 기준)과 법적 의무 기준인 산업안전보건기준에 관한 규칙 제8조가 있으며, 국제적으로는 국제표준화기구와 국제조명위원회가 공동 제정한 ISO/CIE 8995-1 표준이 널리 쓰입니다.
>
> - 작업 정밀도에 따른 법적 최소 기준 (산업안전보건기준 제8조)
> 
>    작업 구분 |법적 최소 조도 |대표적인 작업 및 공간 예시
>    --------|------------|------------------------
>    초정밀 작업 |750 lux 이상 |반도체·전자부품 조립, 초정밀 검사, 정밀 조각
>    정밀 작업 |300 lux 이상 |일반 사무 작업(독서·문서 작성), 인쇄, 정밀 기계 수선
>    보통 작업 |150 lux 이상 |일반 기계 조작, 가공, 용접, 포장 작업
>    그 밖의 작업 |75 lux 이상 |창고 물품 취급, 복도·계단 이동, 단순 하역 작업
>
> - 일상 환경 및 KS A 3011 공간별 권장 기준 비교
>
>   환경 및 공간 (KS A 3011 권장 포함) |일반적인 조도 범위 (lux) |비고
>   ------------------------------|---------------------|---------
>   보름달이 뜬 밤하늘 / 어두운 밤거리 |0.2 ~ 10 lux |센서를 손으로 완전히 가렸을 때와 유사
>   복도 / 계단 / 휴게실 / 창고 |60 ~ 150 lux |이동 및 단순 식별 목적 (KS 표준 100 lx)
>   회의실 / 일반 가정 거실·침실 |150 ~ 300 lux |편안한 일상 활동 (KS 표준 200 lx)
>   일반 사무실 책상 / 학교 교실 |300 ~ 600 lux |실습실 책상에서 가장 흔히 측정되는 범위 (표준 400 lx)
>   설계 제도실 / 정밀 검수대 / 대형 마트 |600 ~ 1,500 lux |높은 집중력과 색 구분이 필요한 간 (표준 1,000 lx)
>   흐린 날 야외 |10,000 ~ 25,000 lux |실내 조명보다 수십 배 밝음
>   맑은 날 한낮 직사광선 |100,000 lux 이상 |스마트폰 손전등을 센서에 바짝 댔을 때 수만 lux 기록
>

## 통합 환경 센서값 읽기 
실습 장비에는 온도, 습도, 기압, 그리고 가스의 일종인 휘발성 유기화합물(VOC)을 측정하는 통합 환경 센서(BME680)가 내장되어 있으며, Tphg 클래스로 이 값들을 읽어옵니다. 온도, 습도, 기압은 즉시 반환되지만, VOC의 정확도를 높이려면 센서 안정화(최소 수분에서 수십분 이상)가 필요하고 측정 시간도 더 걸립니다.

- Tphg(..., *, temp_offset=-2.0, ...): 통합 환경 센서 객체를 생성하고 초기화. 내부적으로 init() 호출
  - 기판 자체 발열을 보정하기 위해 기본 -2.0°C의 온도 오프셋 적용
- init(): 센서를 소프트 리셋하고 공장 보정 계수를 불러와 측정 준비 상태로 설정. deinit() 호출 후 센서를 다시 깨울 때 사용
- deinit(): 내부 가스 히터를 끄고 센서를 초절전 슬립(Sleep) 모드로 전환
- read(gas=False): 한 번의 측정으로 (온도, 기압, 습도, 가스저항) 4가지 값을 튜플로 묶어 반환. 
  - 기본값인 gas=False일 때는 전력 절약을 위해 히터를 끄고 가스 항목에 None을 담아 반환
- iaq(): 모든 환경 지표를 종합해 실내 공기질 지수와 측정값을 (iaq_score, 온도, 기압, 습도, 가스저항) 튜플로 반환.
  - iaq_score는 0(최상)부터 500(최악)까지의 정수이며 숫자가 낮을수록 쾌적한 공기를 뜻함
- burn_in(threshold=0.01, count=10, timeout_sec=180): 가스 센서 히터를 1초 간격으로 예열하며 저항 변화율이 기준치(threshold, 기본 1%) 이내로 연속 count회 안정될 때까지 대기하는 제너레이터. 
  - 매초 (완료여부, 현재저항, 변화율)을 반환하며, 안정화가 완료되면 해당 저항값을 깨끗한 공기 기준점(gas_baseline)으로 자동 등록
- set_temperature_correction(value, relative=True): 센서 및 보드 자체 발열로 인한 온도 오차를 보정. 보정된 온도는 상대습도와 기압 계산식에도 함께 반영됨
- sealevel(altitude=0.0): 현재 측정된 현지 기압과 알고 있는 해발 고도(m)를 바탕으로 해면 기압(hPa)을 역산해 반환
- ltitude(sealevel=1013.25): 기준 해면 기압(hPa, 기본값 1013.25)과 현재 측정된 기압의 차이를 이용해 현재 위치의 해발 고도(m)를 추정해 반환

#### 통합 환경 센서 실습 환경
일반적인 환경 센서는 24시간 365일 상시 동작을 목표로 설계되어, 최소 수 초에서 수십 분 이상 주기로 주변 환경을 측정합니다. 따라서 실습 중에 값이 즉시 변하는 모습을 확인하려면 Auto 제어기의 덮개를 열거나, 단독 IoT 모트를 케이스에서 꺼내어 측정해야 합니다.

#### MOX 가스 센서
MOX(금속산화물, Metal Oxide) 가스 센서는 내부 히터로 감지판을 약 320°C까지 뜨겁게 달군 뒤, 공기 중의 성분이 표면에 닿을 때 변하는 전기 저항(Ohm)을 읽습니다. 공기가 깨끗할수록 저항값이 커지고, 입김이나 알코올 같은 유기화합물(VOC)이 닿으면 저항값이 뚝 떨어집니다.

- 상온에서는 가스 반응이 거의 일어나지 않습니다. 센서 내부에 초소형 히터를 넣어 이산화주석(SnO₂) 같은 금속 산화물 감지막을 약 320°C로 가열해야 비로소 주변 기체와 활발하게 반응합니다.
- 깨끗한 공기 중에서는 산소 분자가 센서 표면에 달라붙어 전자의 이동을 막기 때문에 저항값(Ω)이 높게 나타납니다. 반대로 알코올, 향수, 날숨 속 휘발성 유기화합물(VOC)이 들어오면 표면에 있던 산소와 결합해 날아가면서 전자가 풀려나 저항값이 급격히 떨어집니다.
- 전원이 꺼져 있던 센서 표면에는 공기 중의 수분과 미세 잔류 가스가 달라붙어 있습니다. 전원을 켜고 가열을 시작하면 이 수분이 증발해 날아가고 산소가 빈자리를 다시 채우면서, 수 분에서 수십 분 동안 저항값이 서서히 올라가는 수렴 곡선을 그립니다. 완전히 평형에 도달하기까지는 보통 5분 \~ 30분(새 센서의 첫 구동 시에는 수 시간)이 걸립니다.
- 같은 깨끗한 실내라도 그날의 습도, 기온, 센서 사용 기간에 따라 평상시 저항값은 30,000 Ω이 될 수도 있고 80,000 Ω이 될 수도 있습니다. 따라서 원시 저항 숫자 자체로 오염도를 따지지 않고, `현재 안정된 기준선(Baseline) 대비 갑자기 몇 %나 떨어졌는가`로 공기질을 판별합니다.

Tphg 클래스의 iaq() 메서드는 이렇게 서서히 올라가는 예열 변화를 스스로 학습해 기준선으로 삼기 때문에, 저항 숫자가 오르는 동안에도 IAQ 점수는 흔들림 없이 일정하게 유지됩니다. 이 상태에서 센서에 입김을 불거나 손 소독제를 가까이 가져가면, 저항값이 순간적으로 크게 떨어지면서 IAQ 점수가 즉각 치솟는 것을 확인할 수 있습니다.

### 온도/기압/습도/VOC 읽기

read(True)처럼 인자에 True를 전달하면 온도, 기압, 습도, VOC 가스 저항값을 한 번에 측정해 튜플로 반환합니다. 값을 반복해서 읽을 때는 측정 주기를 최소 1초 이상으로 설정해 사용합니다.

**tphg.py**
```python
# tphg.py
import time
import xnode

tphg = xnode.Tphg()

def setup():
    print("Start...")
    
def loop():
    temp, pres, humi, gas = tphg.read(True) # (온도, 기압, 습도, VOC 가스 저항) 읽기
    result = "Temp: %.2fC | Humidity: %.1f%% | Pressure: %.1f hPa | VOC Gas: %.1f Ohm" % (temp, humi, pres, gas)
    print(result)
    time.sleep_ms(1000)
    return True

def cleanup():
    print("Cleaning up...")
    tphg.deinit()                           # 초절전 모드로 전환

if __name__ == "__main__":
    try:
        setup()
        while loop() is not False:
            pass
    except KeyboardInterrupt:
        print("Abort requested.")
    except Exception as e:
        print("Error occurred:", e)
    finally:
        cleanup()
```

코드를 실행하면 1초 간격으로 온도(°C), 상대습도(%), 대기압(hPa), 그리고 VOC 가스 저항값(Ohm)이 한 줄씩 출력됩니다. 온도와 습도, 기압은 곧바로 현재 실내 환경에 맞는 일정한 값을 보여주지만, VOC 가스 저항값은 실행 직후부터 수 분 동안 숫자가 서서히 올라가는 모습을 볼 수 있습니다.

이는 고장이나 오류가 아니라 센서 내부 히터가 약 320°C로 달궈지면서 표면에 맺혀 있던 수분을 날려 보내고 깨끗한 공기에 적응하는 자연스러운 예열(안정화) 과정입니다. 이 센서는 온도계처럼 고정된 절대 수치를 읽는 부품이 아니며, 직전 값 대비 변화율을 기준으로 해석해야 합니다.

예열이 진행될수록 값의 상승 폭은 점점 줄어들어 완만해집니다. 이 상태에서 센서에 입김을 불거나 손 소독제(알코올)를 가까이 가져가면 서서히 오르던 VOC 가스 저항값이 순간적으로 수십 퍼센트 이상 뚝 떨어지는 급격한 변화가 나타납니다. 이를 통해 주변 공기질이 나빠졌음을 즉시 감지할 수 있습니다.

### 공기질(IAQ) 읽기

앞선 실습에서 확인했듯이 원시 VOC 가스 저항값(Ohm)은 센서 예열 상태나 주변 환경에 따라 계속 변하기 때문에, 숫자만 보고 지금 공기가 좋은지 나쁜지 바로 판단하기 어렵습니다. 이를 해결하기 위해 도입된 실내 공기질 지수(IAQ, Indoor Air Quality)는 실내 공기의 오염도와 열적 쾌적도를 하나의 직관적인 숫자(0~500)로 통합한 지표입니다. 산출된 iaq_score는 숫자가 낮을수록 공기가 깨끗하고 쾌적함을 의미하며, 현장에서 이 점수를 바탕으로 환기 시점을 판단하거나 공기청정기·경고등을 자동 제어하는 기준값으로 활용합니다.

iaq() 메서드는 센서 제조사인 보쉬(Bosch)의 환경 기준을 바탕으로 다음 요소를 가중 합산해 점수화한 iaq_score를 함께 반환합니다.
- VOC 가스 저항 (가중치 65%): 알코올, 향수, 페인트, 사람의 날숨 등 휘발성 유기화합물 농도에 가장 민감하게 반응합니다.
- 상대습도 (가중치 20%): 쾌적 기준(약 45%)에서 벗어나 너무 건조하거나 습할수록 불쾌 점수가 더해집니다.
- 온도 및 기압 (가중치 15%): 실내 적정 온도(약 23°C)와 표준 기압 대비 편차를 반영합니다.

```python
# iaq.py
import time
import xnode

BURN_IN = True  # 빠른 테스트를 위해 생략하려면 False로 설정
tphg = xnode.Tphg()
led = xnode.Led()

def setup():
    print("Start...")
    led.off()
    if BURN_IN:
    for done, gas, diff in tphg.burn_in():
        diff = diff * 100
        print("Gas: %d Ohm (change: %.2f%%)" % (gas, diff))
        if done:
            print("Burn-in complete.")
            break

def loop():
    # iaq()로 공기질 점수, 온도, 기압, 습도, VOC 가스 저항을 모두 읽음
    iaq_score, temp, pres, humi, gas = tphg.iaq()
    result = "IAQ: %3d | VOC Gas: %8.1f Ohm | Temp: %.1f C | Humi: %.1f %%" % (iaq_score, gas, temp, humi)
    print(result)

    if iaq_score > 150:
        led.on()
    else:
        led.off()
        
    time.sleep_ms(2000)
    return True

def cleanup():
    print("Cleaning up...")
    led.off()
    tphg.deinit()

if __name__ == "__main__":
    try:
        setup()
        while loop() is not False:
            pass
    except KeyboardInterrupt:
        print("Abort requested.")
    except Exception as e:
        print("Error occurred:", e)
    finally:
        cleanup()
```

BURN_IN=True로 설정해 코드를 실행하면 setup()에서 VOC 가스 저항 변화율이 1% 이하로 떨어질 때까지 저항값과 변화율을 출력하며 센서를 안정화합니다. BURN_IN=False일 때는 이 과정을 건너뜁니다. loop()는 2초(2,000ms)마다 실내 공기질 점수(IAQ), VOC 가스 저항, 온도, 습도를 한 줄씩 출력합니다. 이때 iaq_score가 150을 초과하면 LED를 켜고, 150 이하이면 LED를 끕니다.

iaq_score에 대해 실제 사무실이나 교실, 가정에 이 값을 적용할 때는 아래 두 가지 원칙을 기억해야 합니다.
- 현재 공간을 기준으로 삼는 '상대 평가' 지표입니다. 전원을 켠 직후 수 분 동안 센서가 적응한 현재 공간의 공기를 '깨끗한 기준선'으로 삼습니다. 만약 처음부터 이미 오염된 밀폐 공간에서 전원을 켰다면, 먼저 창문을 열어 환기한 상태에서 기준점을 잡게 하는 것이 정확합니다.
- 단순 수치가 아닌 '행동 기준(Action Trigger)'으로 사용합니다. 예제 코드의 if iaq_score > 150: 조건처럼 특정 임계값을 넘었을 때 LED 경고등을 켜거나 환풍기 릴레이를 작동시키는 자동화 기준으로 씁니다.

iaq_score 범위 | 공기질 등급 | 현재 실내 상태     | 권장 조치
--------------|----------|-----------------|-------------------------------
0 ~ 50 | 매우 좋음 | 환기가 잘 된 신선하고 쾌적한 공기 | 정상 유지 (경고등 OFF)
51 ~ 100 | 좋음 | 일상 업무나 수업에 지장 없는 평범한 실내 | 별도 조치 불필요
101 ~ 150 | 약간 나쁨 | 사람이 많거나 공기가 서서히 탁해지는 단계 | 민감군 주의, 자연 환기 준비
151 ~ 200 | 나쁨 | 오염 물질 축적으로 졸음·집중력 저하 유발 가능 | 예제 경고등 점등 기준 (> 150), 창문 개방 환기
201 ~ 300 | 매우 나쁨 | 답답함이나 두통을 느낄 수 있는 심한 오염 | 즉시 강제 환기(환풍기 가동) 및 오염원 확인
301 ~ 500 | 위험 | 고농도 유기화합물 노출 등 비정상적 오염 상태 | 오염원 즉시 제거 및 공간 대피 권장


### 기압과 고도 변화
현재 측정 지점의 고도는 구글 어스(Google Earth) 웹사이트나 스마트폰 기본 앱을 쓰면 간단하게  확인할 수 있습니다.

- 구글 어스 웹 (Google Earth) 활용: 브라우저에서 접속해 현재 건물 위치를 클릭하면 화면 오른쪽 아래에 지표면 해발 고도(m)가 바로 표시됩니다.
    - 건물 층수 더하기: 구글 어스가 알려주는 값은 1층 땅바닥 높이입니다. 만약 실습실이 4층이라면 한 층당 약 3.3m씩 계산해 지표면 고도에 약 10m를 더한 값(예: 땅 높이 65m + 4층 10m = 75.0)을 넣으면 훨씬 정확합니다. 

- 아이폰 기본 '나침반' 앱이나 갤럭시 고도계 위젯을 켜면 현재 층수까지 반영된 고도가 바로 나옵니다.


setup() 단계에서 현재 위치 고도를 바탕으로 오늘 날씨의 해면 기압을 스스로 계산해 기준점으로 잡고, loop() 단계에서 실시간 고도 변화를 출력하는 코드입니다.

```python
import time
import xnode

# 구글 어스나 스마트폰으로 확인한 현재 실습실의 해발 고도(m) 설정 (1층 지표면 고도 + 현재 층수 높이 반영)
KNOWN_ALTITUDE = 90
base_sealevel = 1013.25

tphg = xnode.Tphg()

def setup():
    print("Start Smart Altimeter...")
    
    global base_sealevel
    base_sealevel = tphg.sealevel(KNOWN_ALTITUDE)
    print("Known Altitude : %.1f m" % KNOWN_ALTITUDE)
    print("Calc Sea-level : %.2f hPa (Compare with KMA weather!)" % base_sealevel)
    print("-" * 55)
    
def loop():
    pres = tphg.pressure
    # setup()에서 구한 오늘 해면 기압을 기준으로 실시간 고도와 높이 변화량 계산
    curr_alt = tphg.altitude(base_sealevel)
    diff_m = curr_alt - KNOWN_ALTITUDE
    result = "Pressure: %.2f hPa | Altitude: %6.2f m (Diff: %+5.2f m)" % (pres, curr_alt, diff_m)
    print(result)
    time.sleep_ms(1000)
    
    return True

def cleanup():
    print("Cleaning up...")
    tphg.deinit()

if __name__ == "__main__":
    try:
        setup()
        while loop() is not False:
            pass
    except KeyboardInterrupt:
        print("Abort requested.")
    except Exception as e:
        print("Error occurred:", e)
    finally:
        cleanup()
```

코드를 실행하면 입력해 둔 현재 실습실 고도(예: 90.0m)를 바탕으로 오늘 날씨의 해면 기압(Calc Sea-level)을 스스로 역산해 출력합니다. 스마트폰으로 기상청 날씨누리 도시별관측 페이지에 접속해 현재 지역의 실제 해면 기압과 비교해 약 1~2 hPa 이내로 일치하는지 확인해 봅니다. 이는 스마트워치나 등산용 고도계에서 출발 전 ‘고도 영점 조절(Calibration)’을 하는 원리와 똑같습니다. 

이제 보정된 해면 기압을 기준으로 1초마다 실시간 고도(Altitude)와 처음 위치 대비 높이 변화(Diff)가 출력됩니다. USB 선이 연결된 상태에서 IoT 모트를 책상 아래 바닥으로 내려보거나 팔을 뻗어 머리 위로 높이 들어 올려 보세요. 미세한 대기압 차이를 감지해 약 1~2m 내외의 높이 변화까지 실시간으로 구분해 내는 것을 확인할 수 있습니다.

기압 센서는 공기의 미세한 압력 변화에 매우 민감하므로, 창문을 갑자기 여닫거나 에어컨 바람이 직접 닿을 때도 고도 숫자가 살짝 흔들릴 수 있습니다.

> **고도 기준 역산 해면기압과 기상청 해면기압 오차**
>
> 고도를 역산한 해면기압이 1026.54 hPa이고 기상청 발표값이 1027.4 hPa이면, 약 0.86 hPa 차이가 발생하는데, 이는 기상 관측 및 센서 보정 과정에서 매우 자연스럽게 발생하는 오차 범위입니다. 
> - 일반적인 기압 고도계나 단순 역산 공식은 현재 측정된 순간 기온이나 표준 대기 기온 감률을 사용합니다. 반면 기상청(WMO 기준)은 낮과 밤의 급격한 기온 변화가 해면기압 계산에 왜곡을 주는 것을 막기 위해, 현재 기온과 12시간 전 기온의 평균값을 가상의 공기 기둥 온도로 대입하여 해면기압을 산출합니다. 기온 차이에 따라 0.5~1 hPa 내외의 편차가 쉽게 발생합니다.
> - 현재 시각이 17:54이고, 기상청 표에 공개된 최신 값은 16:00(16H) 정각 데이터라면 약 2시간 동안의 기압 변화(일변화 및 기압계 이동)가 반영되지 않은 상태입니다.또한 대표 관측소와 현재 측정한 곳의 수평 거리 및 국지적 기압 차이에 의한 영향으로도 오차가 발생합니다. 
> - 스마트폰이나 보드(BMP280, BME280, LPS22HB 등)에 탑재되는 소형 MEMS 기압 센서는 상대적인 고도 변화(분해능)는 매우 정밀하지만, 절대 기압 정확도(Absolute Accuracy) 오차 스펙 자체가 보통 ±0.5 ~ ±1.0 hPa 수준입니다. 즉, 이 범위는 오차는 정상 범주에 속합니다.
> - 실내에서는 건물 공조(환기) 시스템이나 기밀성으로 인해 외부 대기압과 미세한 압력 차가 발생할 수 있습니다.
