# 容斥原理

<img width="324" height="320" alt="QQ_2026-11-29_14-03-59" src="https://github.com/user-attachments/assets/4f81ab9f-0ee7-467d-ab5c-e786d2e49597" />

韦恩图

`S1 ⋃ S2 ⋃ S3 = S1 + S2 + S3 - S1 ⋂ S2 - S1 ⋂ S3 - S2 ⋂ S3 + S1 ⋂ S2 ⋂ S3`

以此类推

共有 `C_n^1 + C_n^2 + ... + C_n^n = 2^n - 1` 个项

假设现在有 x，x 出现在 k 个集合中：C_k^1 - C_k^2 + C_k^3 - ... + (-1)^{k-1} C_k^k = 1

## 能被整除的数

S2: {2, 4, 6, 8, ...}

S3: {3, 6, 9, ...}

O(2^m) - 65536

|Sp1 ⋂ Sp2 ⋂ ... ⋂ Sp3| = n // (p1 p2 ... pk)

O(2^m * m) 1e6

可以利用位运算来枚举所有集合，选奇数个集合就是正的，偶数为负

```
#include <iostream>
#include <algorithm>

using namespace std;

typedef long long ll;

const int N = 20;

int n, m;
int p[N];

int main()
{
    cin >> n >> m;
    for(int i = 0; i < m; i ++) cin >> p[i];
    
    int res = 0;
    for(int i = 1; i < 1 << m; i ++)
    {
        int t = 1, cnt = 0;
        for(int j = 0; j < m; j ++)
            if(i >> j & 1)
            {
                cnt ++;
                if((ll) t * p[j] > n)
                {
                    t = -1;
                    break;
                }
                t *= p[j];
            }
        
        if(t != -1)
        {
            if(cnt % 2) res += n / t;
            else res -= n / t;
        }
    }
    
    cout << res << endl;
    
    return 0;
}
```

O(2^m * m) 1e6

n 可能小于所有质数的乘积，即 1～n 中不存在能同时被所有质数整除的数

</br>

# 博弈论

</br>

## Nim 游戏

假如有 2，3 两堆石子，先手从第二堆拿走一个石子，随后镜像后手的操作，先手必胜

- 先手必胜状态：有某种方式使得拿完之后剩下的状态是必败状态，那么当前就是必胜状态

- 先手必败状态：不管怎么操作，剩下的状态都是必胜状态

a1, a2, ..., an : a1 ^ a2 ^ ... ^ an = 0，则先手必败，若 a1 ^ a2 ^ ... ^ an = k 先手必胜（异或为 0 不一定所有数成对）

终点时，异或一定为 0，如果当前异或不是 0，那么一定可以通过某种方式让剩下的异或变成 0

假设 x 的二进制表示中最高的一位 1 在第 k 位，那么 a1～an 中一定存在 ai 的第 k 位为 1，此时 ai ^ x < ai。所以可以从 ai 中拿走 ai - (ai ^ x) 个石子，第 i 堆变为 ai ^ x

a1 ^ a2 ^ ... ^ ai ^ x ^ ... ^ an = x ^ x = 0

证明出<b>先手必胜</b>

从 ai 中拿走一些，变为 ai'

假设 a1 ^ a2 ^ ... ^ ai‘ ^ ... ^ an = 0

把上下两个等式左右异或起来，一定成对出现，有 ai' ^ ai = 0，矛盾

```
#include <iostream>
#include <algorithm>

using namespace std;

int main()
{
    int n;
    int res = 0;
    
    cin >> n;
    while(n --)
    {
        int x;
        cin >> x;
        res ^= x;
    }
    
    if(res) puts("Yes");
    else puts("No");
    
    return 0;
}
```

</br>

## SG 函数

定义一个 Mex 运算：设 S 表示一个非负整数集合，定义 mex(S) 为求出不属于集合 S 的最小非负整数的运算

SG 函数：在有向图中，对于每个节点 x，设从 x 出发共有 k 条有向边，分别到达 y1, y2, ..., yk，定义 SG(x) 为 x 的后继节点 y1, y2, ..., yk 的 SG 函数值构成的集合再执行 mex(S) 运算的结果

`SG(x) = mex({SG(y1), SG(y2), ..., SG(yk)})`

特别的，整个有向图游戏 G 的 SG 函数值被定义为有向图游戏起点 s 的 SG 函数值，即 SG(G) = SG(s)

SG(终点) = 0

<img width="448" height="562" alt="QQ_2026-11-29_22-32-03" src="https://github.com/user-attachments/assets/7c14ca0b-60fb-48ff-9b56-f9bc3b24a8f3" />

如果只有一个图，SG(x) = 0 则必败，SG(x) != 0 则必胜

- 任何非零状态都可以到 0，即 SG(x) != 0 则说明 x 可以到 0

- 任何一个 0 状态是到不了 0 的

<hr>

如果只有一个图，那么 SG 函数是可以定义为 01 的。

但可能会有很多个这样的图，玩家不一定只能选择在一个图上进行操作，而是能够选择任何一个图操作

对于多个图，把每一个图的 SG(x) 异或起来：

SG(x1) ^ SG(x2) ^ ... ^ SG(xn) = 0 必败，否则必胜。证明还是使用 Nim 游戏的方式来证明

显著的降低计算量

<img width="884" height="628" alt="QQ_2026-11-29_22-45-50" src="https://github.com/user-attachments/assets/1ed82ab9-9647-47a5-ab03-7b6375b3211d" />

```
#include <iostream>
#include <algorithm>
#include <cstring>
#include <unordered_set>

using namespace std;

const int N = 110, M = 10010;

int n, m;
int s[N], f[M];

int sg(int x)
{
    if(f[x] != -1) return f[x];
    
    unordered_set<int> S;
    for(int i = 0; i < m; i ++)
    {
        int sum = s[i];
        if(x >= sum) S.insert(sg(x - sum));
    }
    
    for(int i = 0; ; i ++)
        if(!S.count(i))
            return f[x] = i;
}

int main()
{
    cin >> m;
    for(int i = 0; i < m; i ++) cin >> s[i];
    
    cin >> n;
    memset(f, -1, sizeof f);
    
    int res = 0;
    for(int i = 0; i < n; i ++)
    {
        int x;
        cin >> x;
        res ^= sg(x);
    }
    
    if(res) puts("Yes");
    else puts("No");
    
    return 0;
}
```























## 公平组合游戏

满足三个条件：

1. 由两名玩家交替行动

2. 在游戏进程的任意时刻，可以执行的合法行动与轮到哪名玩家无关

3. 不能行动的玩家判负

则称为 ICG

## 有向图游戏

任何一个游戏都可以看作是一个图一个状态集。给定一个有向无环图，图中有一个唯一的起点，在起点上放有一颗棋子，两名玩家，交替地把这枚棋子沿有向边进行移动，每次可以移动一步，无法移动者判负。称为有向图游戏

任何一个公平组合游戏都可以转化成有向图游戏：把每个局面看成图中的一个节点，并且从每个局面向沿着合法行动能够到达的下一个局面连有向边。



















































































































































































































































