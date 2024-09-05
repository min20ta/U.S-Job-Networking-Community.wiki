## 스마트컨트랙트 
- 블록체인에 넣어서 실행시킬 수 있는 프로그램 
- Ethereum에서는  스마트컨트랙트 작성을 위하여 Solidity언어사용


#### 커뮤니티정보를 블록체인에 넣기위해, 아이디와 해시값(글내용) 담은 스마트컨트랙트 작성
```
pragma solidity ^0.8.13;
contract chainboard{

string data;
string owner;


    //블록에 저장
    function set(string memory id,string memory datahash) public {
        owner=id;
        data=datahash;
     
    }
}
```
### javascript와 web3

- Geth 콘솔에서 직접 블록체인에 접근하는 것이 아닌, Javascript를 통해서 geth에 연결하여 이더리움을 관리하기위해 web3패키지이용
- 스마트 컨트랙트를 블록체인에 입력하기
- 스마트 컨트랙트를 컴파일하면 data와 abi값이 나온다
- 문제 : 커뮤니티 글자체를 블록체인에 저장하려니 길이에 따라 시간문제와 공간차지 문제가 있어, 이를 해시를 이용해서 해시값으로 변환시켰다
   - SHA-512 와 보안강화를 위한 랜덤salt 사용

```

//블록체인
const Web3=require('web3');
const web3=new Web3();
web3.setProvider(new web3.providers.HttpProvider("http://127.0.0.1:8545")); //안되면 로컬호스트로 바꾸기
const account=web3.eth.accounts[0];
const abi=[{"inputs":[{"internalType":"string","name":"id","type":"string"},{"internalType":"string","name":"datahash","type":"string"}],"name":"set","outputs":[],"stateMutability":"nonpayable","type":"function"}];
const addr="0x2a726fee1121936558d5989f3c60401b950eb765";
const chainboard=web3.eth.contract(abi).at(addr);


// 게시글 작성
router.post('/', (req, res) => {
    const body=req.body;
    const id =body.id;  //받아야하나?
    const category1=body.category1;
    const category2=body.category2;
    const category3=body.category3;
    const content=body.content;
    const contenthash=crypto.pbkdf2Sync(content,crypto.randomBytes(2).toString('hex'), 1, 2, 'sha512').toString('hex').toString();
    let blockhash;

    getConnection((conn)=>{
     
        console.log("db연결성공");


    
        //블록체인에 넣고 해시값가져오기
        chainboard.set(id,contenthash,{from:account, gas:"470000"},
        (err,result)=>{
            if(err){
                console.log("블록체인연결오류");
                console.dir(err);
            }
            const waiting=setInterval(function(){
                const receipt=web3.eth.getTransactionReceipt(result);
                if(receipt){
                    blockhash=receipt.transactionHash.toString();
                    console.log("blockhash: "+ blockhash);
                    clearInterval(waiting);
                    
               

                        const sql1='insert into writeboard(id,category1,category2,category3,jobstatus,content,blockhash,hidden)values(?,?,?,?,(select jobstatus from users where id=?),?,?,"no");';
                        const sql1content=[id,category1,category2,category3,id,content,blockhash];
                        const formatsql1=mysql.format(sql1,sql1content);


                        const sql2='update users set coin=coin+500 where id=?;';
                        const sql2content=[id];
                        const formatsql2=mysql.format(sql2,sql2content);


                        conn.query(formatsql1+formatsql2,
                        (err,result)=>{   //쿼리코드- insert에 서브쿼리쓸때

                        conn.release();
            
                        if(err) {
                            console.log('sql실행 error');
                            console.dir(err);
                        }
                        if(result){
                            console.log('글쓰기저장성공');
                            res.json({ message: '게시글이 작성되었습니다.' });
                            
                        }
                        else{
                            console.log('글쓰기저장실패');
                            res.json({ message: '게시글 저장이 실패했습니다.' });
                        }
                  
                     });

                }
                else{console.log("waiting for mining");}
            }); });


   
    
      

    });
});

module.exports = router;

```


