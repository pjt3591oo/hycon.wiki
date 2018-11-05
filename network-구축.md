# network

해당 페이지는 하이콘 클라이언트 프로그램을 이용하여 인프라를 구축하는 방법에 대해 설명합니다.

### Hycon 클라이언트 프로그램 설치

[설치 바로가기](https://github.com/Team-Hycon/hycon-core/releases)


![](https://postfiles.pstatic.net/MjAxODExMDRfMTA3/MDAxNTQxMzMwMTI0NDIy.IDhOTk8zEIFAtdSz02WfdHLtxfZ1hS7LYO9rzJUc5Pog.ki3VF_QebDcBhOyXUxxEQT2sTbPGVzPlYJ96FLjfIYAg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.15.29.png?type=w773)

현재는 1.0 버전이 가장 최신 버전이며 1.0 버전부터는 고스트 프로토콜이 적용됩니다.
hycon이 지원하는 운영체제는 1.0 기준으로 windows, ubuntu, centos, macos 4개의 시스템에서 제공됩니다. 운영체제에 맞는 파일을 선택하여 설치합니다.

설치후 압축을 풀어주면 다음과 같이 디렉터리를 생성합니다.

※ 디렉터리 구성

```
bundle-macos
├── data/
│   └── clientDist/
│   │   └── bundle.js   
│   │   └── bundle.js.map
│   │   └── styles.css   
│   │   └── styles.css.map
│   └── config.json
│   └── genesis.dat
├── node_modules/
├── config.json         
├── cryptonight.node
├── HID.node
├── hycon
├── launch.sh.command
├── leveldown.node
├── node_sqlite3.node
├── README.md
├── xmrig-opencl
└── webpack.config.js 
```

해당 디렉터리를 환경 변수에 등록하면 hycon을 쉽게 실행할 수 있습니다.
여기서 ./data/config.json이 있는데 이것은 hycon 실행에 필요한 설정이 있습니다. 


```json
{
    "dataGenesis": "./data/genesis.dat",
    "dataRaw": "./data/raw",
    "dataRoot": "./data",
    "dataWallet": "./wallet"
}
```

minerAddress, ghostHeight, txPoolMaxAddresses, txPoolMaxTxsPerAddress를 추가합니다.

```json
{
    "dataGenesis": "./data/genesis.dat",
    "dataRaw": "./data/raw",
    "dataRoot": "./data",
    "dataWallet": "./wallet",
    "minerAddress": "",
    "ghostHeight": 0,
    "txPoolMaxAddresses": 36000,
    "txPoolMaxTxsPerAddress": 64
}
```

디렉터리를 설정해주는 것과 수치를 설정해주는 옵션입니다.

· minerAddress: 블럭 생성시 보상받을 address

· ghostHeight: 몇 번째 블럭을 기준으로 고스트 프로토콜을 적용할지에 대한 수치인데 private인 경우에는 0으로 합니다. 만약 메인넷이라면 317713를 넣어줍니다 (```0```또는 ```317713```으로 설정합니다.).

· txPoolMaxAddresses: tx pool에 몇 개의 address가 포함될 수 있는지에 대한 수치입니다. 

· txPoolMaxTxsPerAddress: tx pool에 최대 얼마만큼의 tx가 저장할 수 있는지에 대한 수치 입니다. hycon은 기본값으로 메모리를 최대 2Gb 까지만 사용하기 때문에 해당 옵션의 수치를 너무 높게 잡으면 정상적으로 실행이 불가능합니다.

4개의 옵션은 초기에 없는데 직접 넣어주면 됩니다.

### hycon 네트워크 구동

앞에서는 hycon 네트워크를 구동하기 위해 필요한 프로그램을 설치하고 실행시 옵션에 대해서 알아보았습니다. 이번에는 2개의 노드를 구동하여 각 노드를 연결한 후 transaction을 발생시켜 보겠습니다.
먼저 2개의 노드를 구성하기 위해 클라이언트 프로그램을 분리하여 관리를 합니다.

* node1

```
node1
├── data/
│   └── clientDist/
│   │   └── bundle.js   
│   │   └── bundle.js.map
│   │   └── styles.css   
│   │   └── styles.css.map
│   └── config.json
│   └── genesis.dat
├── node_modules/
├── config.json         
├── cryptonight.node
├── HID.node
├── hycon
├── launch.sh.command
├── leveldown.node
├── node_sqlite3.node
├── README.md
├── xmrig-opencl
└── webpack.config.js 
```

* node2

```
node2
├── data/
│   └── clientDist/
│   │   └── bundle.js   
│   │   └── bundle.js.map
│   │   └── styles.css   
│   │   └── styles.css.map
│   └── config.json
│   └── genesis.dat
├── node_modules/
├── config.json         
├── cryptonight.node
├── HID.node
├── hycon
├── launch.sh.command
├── leveldown.node
├── node_sqlite3.node
├── README.md
├── xmrig-opencl
└── webpack.config.js 
```

hycon으로 직접 실행할 수 있지만 launch.sh.command를 이용하여 실행할 수 있습니다.

**./node1/launch.sh.command** 스크립트 파일을 열어 수정합니다.

```sh
#!/bin/bash
SCRIPTPATH=$( cd "$(dirname "$0")" ; pwd -P )
cd "$SCRIPTPATH"
./hycon --api --api_port=2442 --cpuMiners=1 $@
```

가장 마지막줄에 ```nonLocal```, ```bootstrap```, ```networkid``` 옵션을 추가해줍니다.

```sh
#!/bin/bash
SCRIPTPATH=$( cd "$(dirname "$0")" ; pwd -P )
cd "$SCRIPTPATH"
./hycon --api --api_port=2442 --cpuMiners=1 --nonLocal --bootstrap --networkid=1234 $@
```

수정했으면 해당 파일을 실행합니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfNTcg/MDAxNTQxMzMyMjUyNzQ4.PMpQdOu-jdQwvUWZEdfsXkZutjd6r_LamrOgydfRKT4g.owUGaMQ8ixXD_hjomhJm4ROOb-GmS_kiPe3v_k0lxagg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.51.06.png?type=w773)


해당 파일을 실행하면 앞의 이미지처럼 비밀번호를 입력하라고 나오는데 계정을 만드는 부분입니다. 비밀번호를 입력합니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfMjA0/MDAxNTQxMzMyMzA1NjQw._Y8i9zPf7zeXv8VW6RL_os16p9tTM0dgjp1x3WirxRwg.sYvE0iTrVuYv4HHpsQ8BznQGue3cGXLXdwsuqNdzgK4g.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.51.51.png?type=w773)

비밀번호를 입력하면 만들어진 address로 마이닝을 구동하면서 다음과 같이 창이 뜹니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfMjY2/MDAxNTQxMzMyMzMyNDk5.X6tjw1y6nXUuz9Sdwpi6mFQUBGyMWHCwbEaE2fxFNQgg.v0erNIc4hg4BTSJegAlGTUAoEZxHdq6OaF2-I7TY32Mg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.51.55.png?type=w773)


block, transaction, address, peer를 확인할 수 있는 페이지를 바로 제공해줍니다. 

ethereum이나 hyperledger fabric 같은 경우는 해당 기능을 사용하기 위해 따로 오픈소스를 활용해야 하는데 hycon에서는 자체적으로 제공해주기 때문에 추가적으로 시스템을 확장하는 번거로움이 없습니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfNjAg/MDAxNTQxMzMyNDgxODA0.2xDvl-LWCUjQ09XKxADgxpF7xA-Fmr82MXgtFI3q7Y4g.7ZIu1dAloD2KEmlj_1Xwu-9XT6zEqdz6YBb6AS7A1Vgg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.54.48.png?type=w773)

![](https://postfiles.pstatic.net/MjAxODExMDRfMjE4/MDAxNTQxMzMyNDg2MTc3.M1JSdOFBa0FOTWDu_ZJNvyfviYAN_nZEHt7s2K00J6wg.zZNR3sCkncyJt2VBAlY4ticXBcFhRhiVF-MZpkYJn5Ig.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.54.51.png?type=w773)

처음에 노드를 실행할 때 입력한 비밀번호로 만들어진 address 입니다. 이 부분은 노드를 처음 실행할 때 딱 한번만 하게 됩니다. 이후 ADD WALLET을 누르면 해당 노드에서 address를 생성합니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfOTkg/MDAxNTQxMzMyNTMxODQ1.ZXxerGC5mb1vxIvP4jzFTXqMI0tY6pZW-8TQz6eZAsQg.R7F4dSf9fpOV1PvaVBL_O09-8jPbC9CvSemKAIOCezAg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.54.53.png?type=w773)

해당 노드에서 연결된 peer들을 확인할 수 있는 페이지 입니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfMTA1/MDAxNTQxMzMyNTU5ODUx.Kcz0ViS2Jq8zPe4l_HozzEv_bvpDFmRQgvXvDr15KrAg.25W6lcfiKaqLyHL-RCyIcClOqUVEwmNHDAwZwn2v-Icg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.54.55.png?type=w773)

이 부분은 mining 정보를 확인할 수 있습니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfNTcg/MDAxNTQxMzMyNjAzOTMy.x4JwZzORrAcXIoD3dBA0LJ18ew9AuwrpKtf5tHL6IRwg.5peFmWrzC383nW3W9zaSKrya386gJO-KNBdCUBolNZcg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_8.56.58.png?type=w773)


노드를 실행하면 노드를 실행한 터미널에서는 각종 정보를 출력해주는데 연결된 피어수와 만들어진 블럭 정보를 출력합니다.


### 실행옵션

이젠 node2를 실행하여 node1과 연결을 해볼껀데 node2를 실행하기 전에 앞에서 설정한 옵션에 대해서 알아보겠습니다.

```bash
./hycon --api --api_port=2442 --cpuMiners=1 --nonLocal --bootstrap --networkid=1234
```

./hycon: hycon 프로그램을 실행
--networkid: networkid로 네트워크 구분, 메인넷일경우 hycon이 들어감
--api: api 사용
--api_port: api로 사용할 port
--cpiMiners: 마이닝할 때 사용할 cpu 코어수
--nonLocal: 이 옵션은 정확히 정의를 못하겠는데 nonLocal을 넣어줘야 정상적으로 api 사용가능
--bootstrap: 해당 옵션은 networkid로 처음 실행되는 노드에 꼭 넣어줘야 하는 옵션

--port: 노드끼리 연결할 때 사용하는 port
--str_port: 마이닝 관련 포트

![](https://postfiles.pstatic.net/MjAxODExMDRfMjA0/MDAxNTQxMzMzMjU5NDM1.nXwRj6cmDZo0yYXHRdZ5sq7h4a5FgQorScitRKhr_T4g.6n88xDEzEPsduhCy4NekHXGhwAUz7SoHQtdqvvOCeVwg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.07.24.png?type=w773)

--help 옵션을 치면 전체 옵션을 볼 수 있습니다.
--peer 옵션은 연결할 피어 정보입니다. ip:port를 입력하면 됩니다.

nonLocal이 원격에서 api 접속 허용에 대한 옵션이라고 나옵니다. varbose 같은 경우는 debug 모드로 이해하면 됩니다.


### node1, node2 연결

***./node2/launch.sh.command*** 스크립트 파일을 열어 수정합니다.

```sh
#!/bin/bash
SCRIPTPATH=$( cd "$(dirname "$0")" ; pwd -P )
cd "$SCRIPTPATH"
./hycon --api --api_port=2443 --cpuMiners=1 --nonLocal --bootstrap --networkid=1234 --peer 127.0.0.1:8148 --port 8149 --str_port 9082 $@
```

networkid는 동일하게 1234를 입력하고 **api_port**, **port, str_port** 는 같은 로컬환경에서 실행하고 있기 때문에 충돌이 나므로 다른 값으로 사용하고 node1과 연결하기 위해 **--peer** 127.0.0.1:8148을 추가합니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfOTQg/MDAxNTQxMzMzNjUyNDUy.c-ClhYKhqLgTYI3FiVriEOp3DlASE-BFRmurnvQGOWwg.nfyFEXeVIArMAn0GEG_6qNyr-eV2a5GP3-Sdrc8I6Tkg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.13.36.png?type=w773)

node2 디렉터리에서 처음 실행되므로 address를 생성합니다.


![](https://postfiles.pstatic.net/MjAxODExMDRfNTQg/MDAxNTQxMzMzNjk0MjAz.jNuKyuOKmiYBSU0pDL0u_Rv2Am7_o1J6Keu41JxUwuAg.Apis38lWEW_RtKjcX8ik_NoxklyOhihLU16Mclt90tUg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.15.08.png?type=w773)

node1을 실행한 터미널 창을 가보면 peers count =1로 표현됩니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfMTUw/MDAxNTQxMzMzNzExNDMy.i0Nxja3njauRrJk1IC_gWSYbpDRm0950W12qcnwHb0Yg.7XlgzT-38_GpnOdwwoLMw5h-JEGJGi92tGvXV31ngqUg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.15.06.png?type=w773)

node2도 마찬가지로 peers count=1로 표현됩니다.

![](https://postfiles.pstatic.net/MjAxODExMDRfMTc3/MDAxNTQxMzMzNzQ0OTc3.2lvtIlFQyOuqHGKHJoP-HDSWVg4c428O6pDjJfB8n9cg.8rCtPXnj_GF9yJCOde6dA12cKrhJLE_X45wOf0_ryNUg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.16.00.png?type=w773)

api_port를 2443으로 설정했기 때문에 2443으로 접속하면 node2로 접속하게 되고 2442로 접속하면 node1로 접속합니다. 각각 페이지에서 peers list 페이지를 가면 각 노드에서 연결된 피어 정보를 확인할 수 있습니다.


![](https://postfiles.pstatic.net/MjAxODExMDRfMTg2/MDAxNTQxMzMzODA5NTQx.DCK1WiZHwbX5fZX7J_pqWzlQiwRBeqzJQyvCdLwfIZEg.F7bSgxmx_eqMgRmoo0Rlc4NmPO9yeMuZguZChlLM4pAg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.16.55.png?type=w773)

![](https://postfiles.pstatic.net/MjAxODExMDRfMTQ2/MDAxNTQxMzMzODE1Mzcw.BgPSpKbiap6pQysIid9bZWrbRbn1yinzybv8XQj-JYMg.Szw67-TcRxybqrZVqGDcC49gwJkRQNuwDu_wIr-hL78g.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.17.02.png?type=w773)

로컬에서 2개의 노드를 연결했기 떄문에 host는 동일하지만  port가 다르게 나옵니다. 정상적으로 피어가 연결된 것을 확인할 수 있습니다.
/로 접속하면 두개의 노드가 경쟁하여 블럭을 생성하는 것을 확인할 수 있습니다.


![](https://postfiles.pstatic.net/MjAxODExMDRfMTk3/MDAxNTQxMzMzOTMzMjM0.zJTqoucCmd4eRoDP2MRdi3WRqZoAU_Eb8ultj0Tl3gkg.og5cNnHYDbN9CCskWT2Vb--LkjuDf4YPUKV45KW5FOgg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-04_%EC%98%A4%ED%9B%84_9.18.36.png?type=w773)

/ 페이지는 node1과 node2과 동일하게 보여줍니다.