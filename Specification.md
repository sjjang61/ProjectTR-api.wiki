protocol struct

-- 파티
struct squad
{
   int heroIdx;
   int posX;
   int posY;
}

struct AccountInfo
{
    string id;
    int level;
    string name;
    int score;
    int[] heroes; ### ???
    list<squad> squad;
}


MatchInfo
{
   AccountInfo enemyAccountInfo;
   list<squad> squad;
   int channelNo;
}


----------------------


sendLogin
-> string id 

recvLogin
< - AccountInfo myAccountInfo;

---------------------------

sendMatch
-> string id;
-> n초 대기 


recvMatch
<- MatchInfo matchInfo;