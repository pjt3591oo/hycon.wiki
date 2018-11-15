# genesis block 생성 후 적용방법

해당 페이지는 genesis block을 커스텀하여 원하는 형태의 네트워크로 hycon 네트워크를 초기화하는 방법을 설명합니다.

### genesis block을 만들기 위한 준비

우선 genesis block을 만들기 위해서는 **```hycon-core```** 코드와 typescript를 실행할 수 있는 **```ts-node```**가 필요합니다.

```bash
$ git clone https://github.com/Team-Hycon/hycon-core
$ sudo npm install -g ts-node
```



### 코드 추가/수정

설치된 hycon-core에서 ```src 디렉터리``` 아래에 다음과 같은 내용으로 **```genesisGenerator.ts```** 파일명을 만들어 줍니다.

* 추가할 코드(전체코드)

```javascript
// ./src/genesisGenerator.ts
import * as fs from "fs"
import * as Long from "long"
import { Address } from "./common/address"
import { GenesisBlock } from "./common/blockGenesis"
import { PublicKey } from "./common/publicKey"
import { GenesisTx } from "./common/txGenesis"
import { GenesisSignedTx } from "./common/txGenesisSigned"
import { Account } from "./consensus/database/account"
import { NodeRef } from "./consensus/database/nodeRef"
import { StateNode } from "./consensus/database/stateNode"
import proto = require("./serialization/proto")
import { FileUtil } from "./util/fileUtil"
import { Hash } from "./util/hash"
import { Wallet } from "./wallet/wallet"

const merkle = require("merkle-lib")
FileUtil.init()

const genesisFilePath = "./data/genesisjimin.dat"
const language = "english"
const nameList = [
    { name: "test1", password: "p", passphrase: "p", balance: 2e09000000000 },
]
const stateNode = new StateNode()
createGenesisBlock().then((genesisBlock: GenesisBlock) => {
    console.log(`Creating genesisBlock done ====>`)
    console.log(genesisBlock)
    checkValidation(genesisBlock)
})
async function createGenesisBlock() {
    const genesisStx = await createWallet()
    const merkleRoot = genesisMerkleRoot(genesisStx)
    const genesisBlock = new GenesisBlock({
        header: {
            difficulty: 0x000000,
            merkleRoot,
            stateRoot: new Hash(stateNode),
            timeStamp: new Date().getTime(),
        },
        txs: genesisStx,
    })
    createGenesisFile(genesisBlock)
    return genesisBlock
}

function genesisMerkleRoot(arr: GenesisSignedTx[]): Hash {
    const values: Uint8Array[] = []
    let outArr: Uint8Array[] = []
    arr.forEach((tx) => {
        const hash = new Hash(tx)
        values.push(hash)
    })
    outArr = merkle(values, Hash.hash)
    return new Hash(outArr[outArr.length - 1])
}

async function createWallet(): Promise<GenesisSignedTx[]> {
    const addressList: Address[] = []
    const arrGenesisSignedTx: GenesisSignedTx[] = []

    for (const name of nameList) {
        let wallet: Wallet
        let mnemonic: string
        do {
            mnemonic = Wallet.getRandomMnemonic(language)
            wallet = Wallet.generate({ language, mnemonic, passphrase: name.passphrase })
        } while (compareFirstLetter(addressList, wallet.pubKey.address()))
        await wallet.save(name.name, name.password)
        const to = wallet.pubKey.address()
        console.log(`Wallet information`)
        console.log(`name:${name.name} / address:${to.toString()} / mnemonic:${mnemonic} / password:${name.password} / passphrase:${name.passphrase}`)

        addressList.push(to)
        const txGenesis = new GenesisTx({
            amount: name.balance,
            to: wallet.pubKey.address(),
        })
        arrGenesisSignedTx.push(wallet.privKey.sign(txGenesis))

        const account = new Account({ balance: name.balance, nonce: 0 })
        const nodeRef = new NodeRef({ address: to, child: new Hash(account) })
        stateNode.nodeRefs.push(nodeRef)
    }
    return arrGenesisSignedTx
}

function compareFirstLetter(addressList: Address[], compareTarget: Address): boolean {
    for (const address of addressList) {
        if (compareTarget[0] === address[0]) { return true }
    }
    return false
}

function createGenesisFile(genesisBlock: GenesisBlock) {
    try {
        fs.writeFileSync(genesisFilePath, proto.GenesisBlock.encode(genesisBlock).finish())
    } catch (e) {
        console.log(e)
    }
}

async function checkValidation(genesisBlock: GenesisBlock) {
    const genesisBlockFromFile = GenesisBlock.loadFromFile(genesisFilePath)
    console.log("GenesisBlock from File Information ======>")
    console.log(genesisBlockFromFile)

    const stateNodeForValidation = new StateNode()
    let i = 0
    let tot: number = 0
    for (const tx of genesisBlockFromFile.txs) {
        const wallet = await Wallet.loadKeys(nameList[i].name, nameList[i].password)
        const address = wallet.pubKey.address()
        if (!tx.to.equals(address)) {
            console.error(`ADDRESS MISMATCH '${tx.to}' =/= '${address}'`)
        } else {
            console.log(`Tx${i} Address verified: ${tx.to}`)
        }
        if (!tx.amount.equals(Long.fromNumber(nameList[i].balance))) {
            console.error(`MINT MISMATCH '${tx.amount}' =/= '${nameList[i].balance}'`)
        } else {
            console.log(`Tx${i} mint verified: ${tx.amount}`)
            tot = tot + parseInt(tx.amount.toString())
        }
        if (!tx.verify()) {
            console.error(`SIGNATURE VERIFY ERROR`)
        } else {
            console.log(`Tx${i} signature verified: ${new PublicKey(tx).address()}`)
        }
        if (!wallet.pubKey.verify(tx)) {
            console.error(`WALLET MISMATCH`)
        } else {
            console.log(`Tx${i} wallet verified: ${wallet.pubKey.address()}`)
            const account = new Account({ balance: tx.amount, nonce: 0 })
            const hash = new Hash(account)
    }
}
```

여기서 원하는 형태의 값으로 수정을 할 수 있습니다. 아마 우리가 수정이 필요한 부분은 3가지 입니다.



```Javascript
const genesisFilePath = "./data/genesisjimin.dat"
const language = "english"
const nameList = [
    { name: "test1", password: "p", passphrase: "p", balance: 12345 },
]
```

해당 코드는 반환될 genesis block 파일 **```생성경로```**, **```생성될 니모닉 언어```**, **```계정 리스트```** 입니다.

생성 경로를 다른곳에 다른 이름으로 만들수 있고, 니모닉 언어를 한글로 하고 싶다면 korea로 하면  됩니다.



계정 리스트는 리스트로 가지고 있기 때문에 다음과 같이 수정할 수 있습니다.

```javascript
const nameList = [
    { name: "test1", password: "p", passphrase: "p", balance: 12345 },
    { name: "test2", password: "p", passphrase: "p", balance: 12345 },
    { name: "test3", password: "p", passphrase: "p", balance: 12345 },
]
```



여기서 중요한 점은 name입니다. name은 곂치지 않게 만들어 줍니다. 또한 balance는 **```decimal```**이 5로 표현되기 때문에 12345 hycon을 지급하고 싶다면 12345 * 10 * 10 * 10 * 10 * 10을 해야합니다. decimal에 따라서 10을 곱합니다.



* 코드수정(**./src/common/blockHeader.ts**)

```Javascript
import blake2b = require("blake2b")
import * as Long from "long"
import * as proto from "../serialization/proto"
import { Hash } from "../util/hash"
import { Address } from "./address"
import { BaseBlockHeader, GenesisBlockHeader } from "./genesisHeader"

export type AnyBlockHeader = (BlockHeader | GenesisBlockHeader)

export class BlockHeader extends BaseBlockHeader {
    public previousHash: Hash[] = []
    public nonce: Long
    public miner: Address

    constructor(header: proto.IBlockHeader) {
        // Consensus Critical
        super()
        this.set(header)
    }

    public set(header: proto.IBlockHeader): void {
        // Consensus Critical
        super.set(header)
        if (header.previousHash === undefined) { throw new Error("Header missing previous hash") }
        if (header.nonce === undefined) { throw new Error("Header missing nonce") }
        if (header.difficulty === undefined || header.difficulty == null || header.difficulty < 0) {
            throw new Error("Header missing difficulty")
        }
        if (header.miner === undefined) {
            throw new Error("Header is missing miner")
        }

        for (const prev of header.previousHash) {
            this.previousHash.push(new Hash(prev))
        }
        this.nonce = header.nonce instanceof Long ? header.nonce : Long.fromNumber(header.nonce, true)
        this.miner = new Address(header.miner)
    }

// . . . 아래 생략 . . .
```

앞의 코드를 다음과 같이 수정합니다.



```Javascript
import blake2b = require("blake2b")
import * as Long from "long"
import * as proto from "../serialization/proto"
import { Hash } from "../util/hash"
import { Address } from "./address"
import { BaseBlockHeader, GenesisBlockHeader } from "./genesisHeader"

export type AnyBlockHeader = (BlockHeader | GenesisBlockHeader)

export class BlockHeader {
    public previousHash: Hash[] = []
    public nonce: Long
    public miner: Address

    constructor(header: proto.IBlockHeader) {
        // Consensus Critical

        this.set(header)
    }

    public set(header: proto.IBlockHeader): void {
        // Consensus Critical
        if (header.previousHash === undefined) { throw new Error("Header missing previous hash") }
        if (header.nonce === undefined) { throw new Error("Header missing nonce") }
        if (header.difficulty === undefined || header.difficulty == null || header.difficulty < 0) {
            throw new Error("Header missing difficulty")
        }
        if (header.miner === undefined) {
            throw new Error("Header is missing miner")
        }

        for (const prev of header.previousHash) {
            this.previousHash.push(new Hash(prev))
        }
        this.nonce = header.nonce instanceof Long ? header.nonce : Long.fromNumber(header.nonce, true)
        this.miner = new Address(header.miner)
    }
    
    // . . . 아래 생략 . . .
```



* 코드수정(**package.json**)

package.json 파일을 다음과 같이 수정합니다. script에 genesis를 추가하여 ts-node를 이용하여 src/genesisGenerator.ts를 실행하는 부분을 자동화 합니다.

```json
{
    "name": "hycon",
    "version": "0.1.0",
    "description": "HYCON Full-node",
    "main": "index.js",
    "bin": "build/src/main.js",
    "pkg": {
        "scripts": "node_modules/stratum/lib/*.js",
        "assets": "mnemonic/*"
    },
    "scripts": {
        "hycon": "./node_modules/.bin/ts-node src/main.ts --port=8148 --str_port=9081 --api --api_port=2442 --cpuMiners=1",
        "nogui": "./node_modules/.bin/ts-node src/main.ts --port=8148 --str_port=9081 --api --api_port=2442 --cpuMiners=1 --noGUI",
        "seed": "./node_modules/.bin/ts-node src/main.ts --port=8148 --str_port=9081 --api --api_port=2442 --cpuMiners=0",
        "protogen": "pbjs -t static-module -w commonjs -o src/serialization/proto.js proto/main.proto &&  pbts -o src/serialization/proto.d.ts src/serialization/proto.js && ./src/serialization/trim_null.sh",
        "debug": "./node_modules/.bin/ts-node --inspect=9231 --inspect-brk src/main.ts  --port=8148 --str_port=9081 --cpuMiners=3 --api --api_port=2442 --networkid=`git rev-parse HEAD` --bootstrap",
        "debugTests": "./node_modules/.bin/ts-node  --inspect=9230 --inspect-brk  test/runner.ts",
        "test": "rm -rf build && tsc && istanbul cover node_modules/jasmine/bin/jasmine.js -x **/proto.*  -- --config=jasmine.json && remap-istanbul -i ./coverage/coverage.json -o ./coverage/remap-report -t html",
        "clear": "rm -rf blockdb* worldstate* rawblock* txDB* peerdb* minedDB*",
        "package": "tsc && pkg package.json",
        "block:build": "cd ./src/api/client && webpack",
        "genesis": "ts-node src/genesisGenerator.ts"
    },
    "author": "Team HYCON",
    "license": "ISC",
    "devDependencies": {
        "@google/maps": "^0.4.5",
        "@types/bip39": "^2.4.0",
        "@types/body-parser": "^1.17.0",
        "@types/command-line-args": "^4.0.3",
        "@types/delay": "^2.0.1",
        "@types/express": "^4.16.0",
        "@types/fs-extra": "^5.0.2",
        "@types/google-map-react": "^0.23.4",
        "@types/ip": "0.0.30",
        "@types/jasmine": "^2.8.8",
        "@types/jsonwebtoken": "^7.2.7",
        "@types/levelup": "git://github.com/OwenDelahoy/levelup-types.git",
        "@types/material-ui": "^0.20.8",
        "@types/node": "^10.3.1",
        "@types/opn": "^5.1.0",
        "@types/qrcode.react": "^0.6.3",
        "@types/react": "^16.3.16",
        "@types/react-addons-update": "^0.14.19",
        "@types/react-copy-to-clipboard": "^4.2.5",
        "@types/react-dom": "^16.0.6",
        "@types/react-paginate": "^4.3.2",
        "@types/react-router": "^4.0.26",
        "@types/react-router-config": "^1.0.7",
        "@types/react-router-dom": "^4.2.7",
        "@types/react-tabs": "^1.0.4",
        "@types/sqlite3": "^3.1.3",
        "awesome-typescript-loader": "^5.0.0",
        "css-loader": "^0.28.7",
        "extract-text-webpack-plugin": "^4.0.0-beta.0",
        "google-map-react": "^1.0.2",
        "istanbul": "^0.4.5",
        "jasmine": "^3.1.0",
        "material-design-lite": "^1.3.0",
        "material-ui": "^0.20.1",
        "nodemon": "^1.17.5",
        "protobufjs": "^6.8.6",
        "qrcode.react": "^0.8.0",
        "react-addons-update": "^15.6.2",
        "react-copy-to-clipboard": "^5.0.1",
        "react-paginate": "^5.2.3",
        "react-tabs": "^2.2.2",
        "remap-istanbul": "^0.11.1",
        "source-map-loader": "^0.2.3",
        "style-loader": "^0.19.0",
        "ts-node": "4.0.1",
        "tslint": "^5.10.0",
        "typescript": "^2.9.1",
        "webpack": "^4.20.2",
        "webpack-cli": "^3.1.1"
    },
    "dependencies": {
        "@glosfer/bitbox-app-hycon": "0.0.3",
        "@glosfer/bitbox-nodejs": "1.0.3",
        "@glosfer/hw-app-hycon": "0.0.8",
        "@ledgerhq/hw-transport-node-hid": "^4.13.0",
        "@material-ui/core": "^1.2.0",
        "base-58": "0.0.1",
        "bip39": "^2.5.0",
        "blake2b": "^2.1.2",
        "body-parser": "^1.18.3",
        "command-line-args": "^5.0.2",
        "es5class": "^2.3.1",
        "express": "^4.16.3",
        "fs-extra": "^5.0.0",
        "hdkey": "^1.0.0",
        "input": "^1.0.1",
        "ip": "^1.1.5",
        "ipaddr.js": "^1.8.1",
        "levelup": "^2.0.2",
        "log4js": "git+https://github.com/Team-Hycon/log4js-node.git",
        "log4js-protractor-appender": "^1.1.2",
        "merkle-lib": "^2.0.10",
        "nat-upnp": "^1.1.1",
        "netmask": "^1.0.6",
        "node-cryptonight": "git://github.com/dev-jbam/node-cryptonight.git",
        "node-ssdp": "^3.3.0",
        "opn": "^5.3.0",
        "print-message": "^2.1.0",
        "react": "^16.4.0",
        "react-dom": "^16.4.0",
        "react-router": "^4.2.0",
        "react-router-config": "^1.0.0-beta.4",
        "react-router-dom": "^4.2.2",
        "reflect-metadata": "^0.1.12",
        "rocksdb": "git+https://github.com/Team-Hycon/rocksdb.git",
        "secp256k1": "^3.5.0",
        "sha256": "^0.2.0",
        "sqlite3": "^4.0.0",
        "sqlite3-: "^0.2.7"
    }
}
```



### genesis block 생성

```Bash
$ cd /             # 앞에 설치된 hycon-core의 절대경로로 이동해준다.
$ npm run genesis  # ts-node를 이용하여 ./src/genesisGerator.ts를 실행
```



* 결과

```Bash
> hycon@0.1.0 genesis /Users/bagjeongtae/Desktop/hycon-core
> ts-node src/genesisGenerator.ts

Wallet information
name:test2 / address:H3FB4PRXjdeZ26q5KtnqYtxdVKtsScvnY / mnemonic:primary ribbon chef feel pause green swamp weather festival concert thrive oak / password:p / passphrase:p
Wallet information
name:test3 / address:H4R8JY67sxFAHLjGFAjd6pFE9KAJWDuGq / mnemonic:ritual appear paddle habit suggest bleak author episode nice clump text leopard / password:p / passphrase:p
Creating genesisBlock done ====>
GenesisBlock {
  txs:
   [ GenesisSignedTx {
       to: [Address],
       amount: [Long],
       signature:
        <Buffer 5f f7 7e 0d 18 68 3c d2 59 96 11 e1 60 3a 1f dc ec 05 19 ba cf 67 a1 99 18 7c 0a 6c b0 97 90 70 74 66 12 ba 11 ab a8 f5 9d 91 5e 4d 98 2b 59 df 1e 44 ... >,
       recovery: 0 },
     GenesisSignedTx {
       to: [Address],
       amount: [Long],
       signature:
        <Buffer 61 00 2c bb 9a fc 59 8d 63 e2 41 fe 33 8b 9a d4 8a 64 a9 06 4b 60 4f 75 8f 9b 3a 3f 23 00 15 68 44 2c 58 70 8d 21 bf 6f 3f 09 a6 28 14 0c a0 84 74 5f ... >,
       recovery: 0 } ],
  header:
   BaseBlockHeader {
     merkleRoot:
      Hash [Uint8Array] [
        62,
        47,
        56,
        100,
        75,
        192,
        132,
        242,
        122,
        55,
        142,
        117,
        228,
        18,
        150,
        195,
        221,
        235,
        165,
        41,
        164,
        25,
        230,
        252,
        119,
        229,
        36,
        122,
        95,
        77,
        199,
        173 ],
     stateRoot:
      Hash [Uint8Array] [
        16,
        90,
        239,
        174,
        55,
        38,
        145,
        159,
        0,
        154,
        35,
        200,
        159,
        116,
        137,
        25,
        163,
        42,
        235,
        66,
        203,
        177,
        97,
        49,
        100,
        183,
        35,
        95,
        73,
        26,
        243,
        179 ],
     timeStamp: 1542202857335,
     difficulty: 0 } }
GenesisBlock from File Information ======>
GenesisBlock {
  txs:
   [ GenesisSignedTx {
       to: [Address],
       amount: [Long],
       signature:
        <Buffer 5f f7 7e 0d 18 68 3c d2 59 96 11 e1 60 3a 1f dc ec 05 19 ba cf 67 a1 99 18 7c 0a 6c b0 97 90 70 74 66 12 ba 11 ab a8 f5 9d 91 5e 4d 98 2b 59 df 1e 44 ... >,
       recovery: 0 },
     GenesisSignedTx {
       to: [Address],
       amount: [Long],
       signature:
        <Buffer 61 00 2c bb 9a fc 59 8d 63 e2 41 fe 33 8b 9a d4 8a 64 a9 06 4b 60 4f 75 8f 9b 3a 3f 23 00 15 68 44 2c 58 70 8d 21 bf 6f 3f 09 a6 28 14 0c a0 84 74 5f ... >,
       recovery: 0 } ],
  header:
   BaseBlockHeader {
     merkleRoot:
      Hash [Uint8Array] [
        62,
        47,
        56,
        100,
        75,
        192,
        132,
        242,
        122,
        55,
        142,
        117,
        228,
        18,
        150,
        195,
        221,
        235,
        165,
        41,
        164,
        25,
        230,
        252,
        119,
        229,
        36,
        122,
        95,
        77,
        199,
        173 ],
     stateRoot:
      Hash [Uint8Array] [
        16,
        90,
        239,
        174,
        55,
        38,
        145,
        159,
        0,
        154,
        35,
        200,
        159,
        116,
        137,
        25,
        163,
        42,
        235,
        66,
        203,
        177,
        97,
        49,
        100,
        183,
        35,
        95,
        73,
        26,
        243,
        179 ],
     timeStamp: 1542202857335,
     difficulty: 0 } }
Tx0 Address verified: H3FB4PRXjdeZ26q5KtnqYtxdVKtsScvnY
MINT MISMATCH '18446744073709551615' =/= 'Infinity'
Tx0 signature verified: H3FB4PRXjdeZ26q5KtnqYtxdVKtsScvnY
Tx0 wallet verified: H3FB4PRXjdeZ26q5KtnqYtxdVKtsScvnY
TX0 account: BtHVXrACkyuzxjp7EAqaWXmCAnx3YNRYb4zPQHCiU4Bp

Tx1 Address verified: H4R8JY67sxFAHLjGFAjd6pFE9KAJWDuGq
MINT MISMATCH '18446744073709551615' =/= 'Infinity'
Tx1 signature verified: H4R8JY67sxFAHLjGFAjd6pFE9KAJWDuGq
Tx1 wallet verified: H4R8JY67sxFAHLjGFAjd6pFE9KAJWDuGq
TX1 account: BtHVXrACkyuzxjp7EAqaWXmCAnx3YNRYb4zPQHCiU4Bp

Total Amount Minted 0 (0%)
Timestamp verified: 2018-11-14 22:40:57 2018-11-14 22:40:57
Merkle Root verified: 5Bk3Gb7LuvfDcjr6y4RSbdcKATL5Dw848yoGbvgJEA44
StateRoot verified 26qwxtCoeVQFoUKVMAXPuMFXVPXmyghJzJdnDtwLqk7U
Difficulty verified 0
```



터미널에서는 정상적으로 account가 만들어졌다고 뜹니다. 여기서 중요한건 초기에 출력되는 wallet infomation 부분입니다.

```Bash
Wallet information
name:test2 / address:H3FB4PRXjdeZ26q5KtnqYtxdVKtsScvnY / mnemonic:primary ribbon chef feel pause green swamp weather festival concert thrive oak / password:p / passphrase:p
Wallet information
name:test3 / address:H4R8JY67sxFAHLjGFAjd6pFE9KAJWDuGq / mnemonic:ritual appear paddle habit suggest bleak author episode nice clump text leopard / password:p / passphrase:p
```



그리고 data 디렉터리와 wallet 디렉터리에는 변화가 생깁니다.

![](https://postfiles.pstatic.net/MjAxODExMTRfMTg4/MDAxNTQyMjAzMDIxMTkw.LKSYkKvDBx4KUTa7uoLJu6Wt1HkpDiQl5q8Olna9PM0g.MlJLqLHcFFRH5UdRwDQLmjzunvA2v5KD9-f8n0uLMlIg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-14_%EC%98%A4%ED%9B%84_10.43.20.png?type=w773)

genesisjimin.dat은 앞에서 설정한 ```genesisFilePath```입니다. genesis block 정보입니다.



![](https://postfiles.pstatic.net/MjAxODExMTRfMTc0/MDAxNTQyMjAzMTI1MzQ5.DXlK3Qq0hdIPnKTSdnKXNYr7dFTE6PbxPOD1H6A0TzIg.kLxZu7LeHxMeRzTzYEAcZ6JnjJPoD8H_6JcjU2iBHjEg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-14_%EC%98%A4%ED%9B%84_10.45.09.png?type=w773)

wallet은 **rootKey**에 name으로 지정한 address 정보가 담겨있는 address 파일입니다. 그리고 **public* 파일이 생성 되는데 여기에는 ```name:어쩌구 저쩌구,name:어쩌구저쩌구``` 형태로 쭉 나열되있습니다. 



rootKey에 있는 파일과 public에 담겨있는 정보는 해당 address를 복구할 때 사용됩니다. 복구하는 방법은 여러가지가 있는데 여기서는 public에 있는 파일 내용과 rootKey에 있는 파일을 가지고 복구하는 방법을 알아보겠습니다.

 

### genesis block, address 복구 적용

* genesis block 적용

[hycon release 파일 다운받기](https://github.com/Team-Hycon/hycon-core/releases) 해당 페이지로가서 os에 맞는 버전을 설치합니다.



```Bash
$ cd bundle-macos  # 운영체제 버전에 따라서 디렉토리 이름이 다름
$ cd data          # genesis block 파일이 있는 위치
$ rm genesis.dat   # 기존 genesis block 파일 삭제
```

기존의 genesis block 파일을 삭제한 후 아까 만든 genesisjimin.dat 파일을 genesis.dat으로 바꿔서 넣어주던가 config.json 파일을 수정합니다.



```Json
{
    "os" : "mac",
    "dataGenesis": "./data/genesis.dat",
    "dataRaw": "./data/raw",
    "dataRoot": "./data",
    "dataWallet": "./wallet",
    "minerAddress": "H3FB4PRXjdeZ26q5KtnqYtxdVKtsScvnY",
    "ghostHeight": 0,
    "txPoolMaxAddresses": 36000,
    "txPoolMaxTxsPerAddress": 64
}
```



minerAddress는 앞에서 생성한 계정으로 마이닝을 할 경우 생성된 계정을 넣어주면 되고 만약 새로운 마이닝 계정을 만들고 싶다면 비워주면 됩니다. 



* address 복구

address를 복구할 땐 **```wallet/rootKey/```**에서 옮길 address 파일과 **```wallet/public```**에 명시된 **```name:어쩌구 저쩌구```**를 그대로 hycon release 받은거에다가 그대로 옮겨줍니다. Public 같은 경우는 내용만 옮겨주면 됩니다.

![](https://postfiles.pstatic.net/MjAxODExMTRfMjc4/MDAxNTQyMjA2OTc0Njc3.wEwmzVAxbul39oS8_5W5Dc5UNqAutOaigwfFn5zxe4Ig.nkerePYKTaYwc601ksxUtV0fSXwUmg86r1DlizsIlpMg.PNG.pjt3591oo/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-11-14_%EC%98%A4%ED%9B%84_11.49.20.png?type=w773)



* 실행

실행하기 앞서서 launch.sh.command 파일을 수정후 실행합니다.

```
$ vim launch.sh.command
```



```Bash
#!/bin/bash
SCRIPTPATH=$( cd "$(dirname "$0")" ; pwd -P )
cd "$SCRIPTPATH"
./hycon --api --api_port=2442 --cpuMiners=1 --nonLocal --bootstrap --networkid=1234 $@
```



```
$ ./launch.sh.command
```



노드를 실행 후 http://127.0.0.1:2442/wallet 접속하면 genesis로 생성한 계정을 확인할 수 있습니다.