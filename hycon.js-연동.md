# hycon.js 연동

현재는 node.js에서만 사용가능

## Table Of Contents

* [node 연결](#node)
* [account](#account)
* [transaction](#transaction)
* [block](#block)

#### node

```javascript
let Hycon = require('hycon')

try {
    // hycon 노드연결 객체 생성
    let hycon = new Hycon('http://127.0.0.1:2442')
    // 연결정보 가져오기
    console.log(hycon.getProvider) 

    // hycon 노드변경
    hycon.setProvider = 'http://127.0.0.1:2442' 
    // 연결정보 가져오기
    console.log(hycon.getProvider)
} catch (err) {
    console.log(err)
}
```

#### account

* 생성

```javascript
let Hycon = require('..')

 // hycon 노드연결 객체 생성
let hycon = new Hycon('http://127.0.0.1:2442');

(async () =>{

    try {
        let wallet = await hycon.newAccount({
            name: "tttttt",
            hint: "test",
            password: "tttttt"
        })
    
        console.log(wallet)
    } catch (err) {
        console.log(err)
    }

})()
```

* 결과

```bash
{ mnemonic: 'wedding scissors symptom shield tumble math receive size cheap account cash embody',
  privateKey: '6241d2f480bb0f0f188e303ffa5768d3311d1d1d855ba74ace914bee49eb33bc',
  address: 'HTCMhEGub1xpFxdR4YSEXmThqAJmE4me' }
```

* 잔액조회

```javascript
let Hycon = require('..')

 // hycon 노드연결 객체 생성
let hycon = new Hycon('http://127.0.0.1:2442');

(async () =>{
    try {
        let wallet = await hycon.newAccount({
            name: "tttttt",
            hint: "test",
            password: "tttttt"
        })
        
        let balance = await hycon.getBalance(wallet.address)
        console.log(balance)
    } catch (err) {
        console.log(err)
    }
})()

```

* 결과

```bash
'0.0'
```

#### transaction

* transaction 발생

```javascript
let Hycon = require('..')

 // hycon 노드연결 객체 생성
let hycon = new Hycon('http://127.0.0.1:2442');

function sleep(ms){
    ts1 = new Date().getTime() + ms;
    do ts2 = new Date().getTime(); while (ts2<ts1);
}
  
(async () => {
    try {
        let wallet = await hycon.newAccount({
            name: "tttttt",
            hint: "test",
            password: "tttttt"
        }) // 지갑생성

        let txHash = await hycon.sendTransaction({
            privateKey: "e80d70c64c6917f5d2dd083ebabf307647c749c7685e6f1f2dd82eb0c1573490",
            from: "HNw2nrmkXdpE8sCD26VyMvjLg5RsBRUY",
            to: wallet.address,
            amount:10,
            fee: 1
        }) // 생성된 지갑으로 트랜잭션 발생트랜잭션 발생

        
        await sleep(20000) // 바로 txHash를 조회하면 조회안됨(pending 중인 트랜잭션 조회안됨)
        let tx = await hycon.getTransaction({txHash: txHash.txHash})

        console.log(tx)
    } catch (err) {
        console.log(err)
    }
})()
```

* result

```bash
{ hash: 'CfdSaZSwweeiXZyHRiKjinzZxnc1yXf5X1GqeHX7qVa8',
  amount: '10',
  fee: '1',
  from: 'HNw2nrmkXdpE8sCD26VyMvjLg5RsBRUY',
  to: 'H44r8nB1Lk7NGruSmdbWE6VSmMzXn8vT1',
  blockHash: 'DTinFGuYKjeXZ3Eb4TqzcUEE2FWVGqFfproG2oLEXvN2',
  nonce: 457,
  receiveTime: 1541127506880,
  estimated: '11',
  confirmation: 0 }
```

#### block

* block 조회

```javascript
let Hycon = require('hycon')

let hycon = new Hycon('http://127.0.0.1:2442');

(async () =>{
    try {
        
        let blockInfo0 = await hycon.getBlock({
            height: 1
        })

        let blockInfo1 = await hycon.getBlocks({
            pagination: 0
        })
        
        console.log(blockInfo1)
        console.log(blockInfo0)
    } catch (err) {
        console.log(err)
    }
})()
```

* result

```bash
[ { hash: '8FBHxpniTp28woezavuczqnFFauMAskRjWTjwyD2TuV7',
    difficulty: '2.9333277662724167e-4',
    height: 6506,
    size: 150,
    txs: [],
    timeStamp: 1541215492088,
    prevBlock: [ [Object] ],
    nonce: '000000000000002f',
    miner: 'H2KNRyNqK6gVzEKWRPpBwvEX5NewUFSrP' },
  { hash: 'CGaVf4QUhcY4bFe87APJCfWE9BrF9V8icPnKjuyFGHo6',
    difficulty: '2.931621436424278e-4',
    height: 6507,
    size: 150,
    txs: [],
    timeStamp: 1541215545433,
    prevBlock: [ [Object] ],
    nonce: '000000000000002e',
    miner: 'H4BD5cctief2kL69RssTAy2yCoXFL4LXe' }]
{ hash: '32MobLhudWy73L5nCCwv7MZV9TajtTdWQG3TapRDKFHb',
  difficulty: '9.765625e-4',
  stateRoot: '7vrrxRAdiiyt1oa6Jo8vL6uTnSqFNTTZ3aaqJGXqydDL',
  merkleRoot: 'xyw95Bsby3s4mt6f4FmFDnFVpQBAeJxBFNGzu2cX4dM',
  txs: [],
  height: '1',
  timeStamp: 1540951303960 }
```