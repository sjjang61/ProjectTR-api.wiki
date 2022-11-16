## 1. User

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

## 2. Match

MatchInfo
{
   AccountInfo enemyAccountInfo;
   list<squad> squad;
   int channelNo;
}


## 3. Flow

sendLogin
-> string id 

recvLogin
< - AccountInfo myAccountInfo;



sendMatch
-> string id; (wating n seconds)


recvMatch
<- MatchInfo matchInfo;