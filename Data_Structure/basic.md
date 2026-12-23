# 模拟栈

```
const int N = 100010;

int stk[N], tt;

//insert
stk[++ tt] = x;

// pop
tt --;

if(tt > 0) not empty;
else empty;

// top
stk[tt]
```

# 模拟队列

```
int q[N], hh, tt = -1;

q[++ tt] = x;

hh ++;

if(h <= tt) not empty;
else empty;

// 对首
q[hh]
```

# 单调栈

给定一个序列，找到序列中的每一个数左边离他最近且比他小（左大 右小 只要单调都可以）的数在哪里。

考虑使用双指针，在枚举过程中可以使用一个栈存 i 左边的所有元素，只要存在 ax >= ay && x < y 这样的逆序关系就可以删掉 ax，所以剩下的这个序列就一定是单调关系的了，只要栈顶 stk[tt] > ai，栈顶就可以删掉，可能一直删知道遇到小于 ai 的值

<b>这是维护值的单调栈，一般都使用维护坐标的单调栈</b>

```
#include <iostream>

using namespace std;

const int N = 100010;

int n;
int stk[N], tt;

int main()
{
    cin >> n;
    
    for(int i = 0; i < n; i ++)
    {
        int x;
        cin >> x;
        while(tt && stk[tt] >= x) tt --;
        if(tt) cout << stk[tt] << ' ';
        else cout << -1 << ' ';
        
        stk[++ tt] = x;
    }
    
    return 0;
}
```

因为每个元素最多只会入栈出栈至多一次，所以是 O(n)

# 单调队列

优化思路是一样的

暴力来做 O(kn)

<img width="1134" height="234" alt="QQ20261220-215305_20d3fdf6-e6c0-4448-8792-a6cfc667a5b2" src="https://github.com/user-attachments/assets/2b18c7a0-d4a7-4fe0-89ee-d0db455990e4" />

3 和 -1 比 -3 大且位置更加靠前，都删除

在滑动窗口中，窗口可以利用队列来维护，只要队列中存在逆序对就把大的点删除，那么就会变成一个严格单增的队列，最小值就是对首 q[hh]

单调队列存的是下标

```
#include <iostream>
#include <algorithm>

using namespace std;

const int N = 1000010;

int n, k;
int a[N], q[N];

int main()
{
    cin >> n >> k;
    for(int i = 0; i < n; i ++) cin >> a[i];
    
    int hh = 0, tt = -1;
    for(int i = 0; i < n; i ++)
    {
        if(hh <= tt && i - k + 1 > q[hh]) hh ++;
        while(hh <= tt && a[q[tt]] >= a[i]) tt --;
        q[++ tt] = i;
        if(i >= k - 1) cout << a[q[hh]] << ' ';
    }
    
    puts("");
    
    hh = 0, tt = -1;
    for(int i = 0; i < n; i ++)
    {
        if(hh <= tt && i - k + 1 > q[hh]) hh ++;
        while(hh <= tt && a[q[tt]] <= a[i]) tt --;
        q[++ tt] = i;
        if(i >= k - 1) cout << a[q[hh]] << ' ';
    }
}
```

# KMP








































