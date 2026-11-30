### 定长滑动窗口套路

通常遍历右端点 `i` , 右端点为 `i` 时，由于窗口长度为 `k`，所以窗口左端点为 `i - k + 1`

此类题型可以用三步解决：

1. **入**：下标为 `i` 的元素（右端点元素）进入窗口，更新相关统计量。如果窗口左端点 `i−k+1<0`，说明尚未形成第一个窗口，重复第一步。
2. **更新答案**：此时窗口长度为 `k`，符合题目要求，用相关统计量更新答案。
3. **出：**下标为 `i−k+1` 的元素（左端点元素）离开窗口，更新相关统计量，为下一个循环做准备。注：元素离开窗口后，窗口长度为 `k−1`。下一轮循环元素进入窗口后，窗口长度为 `k`。

补充：为什么窗口右端点为 `i` 的时候，左端点是 `i−k+1`？

答：对于窗口（闭区间）`[L,R]` 来说，`[L,R]` 里面的元素个数为 `R−L+1`。比如 `[2,5]` 里面有 `2,3,4,5` 一共 `5−2+1=4` 个数。如果窗口长度为 `k`，即 `R−L+1=k`，解得 `L=R−k+1`。所以右端点为 `R` 的时候，左端点为 `R−k+1`。

### NO.1456 定长子串中元音的最大数目

【分析】子串要求字符在原字符串中连续出现，并且保持原来的顺序。

```python
class Solution:
    def maxVowels(self, s: str, k: int) -> int:
        ans = 0
        vowel = 0

        for i,c  in enumerate(s):
            # 1. 右端点加入窗口
            if c in "aeiou":
                vowel += 1
            
            # 计算左端点
            left = i - k + 1
            if left < 0: # 窗口长度不足K，尚未形成第一个窗口
                continue
            
            # 2. 更新答案
            ans = max(ans,vowel)

            # 3. 左端点离开窗口
            if s[left] in "aeiou":
                vowel-=1
        return ans
```



### NO.643 子数组最大平均数 I

【分析】要特别注意更新答案的位置，不能再判断是否形成窗口之前，不然如果全是负数，还没有形成窗口时，就更新了答案，这个时候答案永远不会被更新

```python
class Solution:
    def findMaxAverage(self, nums: list[int], k: int) -> float:
        ans = -inf
        tmp = 0

        for right, x in enumerate(nums):
            # 1. 右端点加入窗口
            tmp += x

            # 计算左窗口位置
            left = right + 1 - k
            if left < 0: # 此时尚未形成第一个窗口，直接跳过
                continue
            
            # 2. 更新统计量
            ans = max(ans,tmp/k)
            
            # 3. 左端点离开窗口
            tmp -= nums[left]
        return ans
```

### NO.1343 大小为 K 且平均值大于等于阈值的子数组数目

```python
class Solution:
    def numOfSubarrays(self, arr: list[int], k: int, threshold: int) -> int:
        ans = 0
        tmp = 0

        for right, x in enumerate(arr):
            # 1. 右端点加入窗口
            tmp += x

            # 2. 计算左端点
            left = right + 1 - k
            if left < 0:
                continue
            
            # 3. 更新统计量
            if tmp / k >= threshold:
                ans += 1
            
            # 4. 左端点离开窗口
            tmp -= arr[left]

        return ans
```

### NO.2090 半径为 k 的子数组的平均值

【分析】 题目要求使用的是整数除法，所以必须用 `//`

这里的 i 是整个窗口的右端点，不是窗口中间那个数，所以是能遍历到最后一个数的

注意，串口长度是 左边 k 个 + 右边 k 个 + 自己，所以窗口长度是 `2k + 1`

```python
class Solution:
    def getAverages(self, nums: List[int], k: int) -> List[int]:
        n = len(nums)
        ans = [-1] * n
        tmp = sum(nums[0:k])
        if k == 0:
            return nums
        if n < 2 * k + 1:
            return ans
        tmp = sum(nums[0: 2*k])
        for i in range(2*k, n):  # 这里的i是窗口的右端点，不是窗口中间那个点
            # 1. 右端点加入窗口
            tmp += nums[i]

            # 2.更新统计量
            ans[i-k] = tmp//(2*k + 1)

            # 3. 左端点离开窗口
            tmp -= nums[i-2*k]
        return ans
```

### NO.2379 得到 k 个黑块的最小涂色次数

【分析】本题依然可以用定长滑动窗口来完成，唯一的要求是要对题目意思进行一个转换，也就是求包含 包含最少白块的 k 窗口 

```python
class Solution:
    def minimumRecolors(self, blocks: str, k: int) -> int:
        ans = inf
        tmp = 0  # tmp是白块的数量，必须初始化为0
        for right,x in enumerate(blocks):
            # 1. 右端点进入窗口
            if x == 'W':
                tmp += 1
            # 2. 计算左端点
            left = right - k + 1
            if left < 0:
                continue
            # 3. 更新统计量
            ans = min(ans, tmp)
            # 左端点离开窗口
            if blocks[left] == 'W':
                tmp -= 1
        return ans
```

### NO.2841 几乎唯一子数组的最大和

【分析】本题需要用hash表维护一下窗口内有哪些元素，以及这些元素出现的次数。题目要求窗口内的元素，至少有m个互补相同，那么hash表的长度就可以作为指标计算。

另外，更新hash表的时候，如果一个元素的出现次数为 0 了，此时删除这个元素，否则 len(cnt) 会多算

```python
class Solution:
    def maxSum(self, nums: List[int], m: int, k: int) -> int:
        if k<m:
            return 0

        ans = 0
        cnt = Counter()
        s = 0
        for right, x in enumerate(nums):
            # 右端点进入窗口
            cnt[x] += 1
            s += x

            # 计算左端点
            left = right - k + 1
            if left < 0:
                continue
            
            # 更新相关统计量
            if len(cnt) >= m:
                ans = max(ans, s)

            # 左端点离开窗口
            out = nums[left]
            s -= out
            cnt[out] -= 1
            if cnt[out] == 0:
                del cnt[out]
        return ans 
```

### NO.2461 长度为 K 子数组中的最大和

【分析】本题和2841不同，本题要求窗口内的数字完全不同，不能出现重复数字

本题还要注意，最后删除左端点的时候，不能直接删除，因为可能有多个连续的相同的被统计了，需要判断。直接删除不判断：如果数组里有连续重复元素（如 `[9, 9, 9, 1], k = 3`），当第一个 `9` 离开窗口时，`del cnt[9]` 就把 `{9: 3}` 彻底删掉了

```python
class Solution:
    def maximumSubarraySum(self, nums: List[int], k: int) -> int:
        ans = 0
        s = 0
        cnt = Counter()
        for right, x in enumerate(nums):
            # 1. 右端点加入窗口
            cnt[x] += 1
            s += x
            # 2. 计算左端点坐标
            left = right - k + 1
            if left < 0:
                continue
            # 3. 更新相关统计量
            if len(cnt) == k:
                ans = max(ans, s)
            # 4. 左端点离开窗口
            out = nums[left]
            s -= out
            cnt[out] -= 1
            if cnt[out] == 0:
                del cnt[out]

        return ans        
```

### NO.1423 可获得的最大点数

【分析】本题需要仔细分析题目，转换题目要求，由于拿走的点数和 + 剩下的点数和 = 所有点数和 = 常数，所以为了最大化拿走的点数和，应当最小化剩下的点数和。由于只能从开头或末尾拿牌，所以最后剩下的牌必然是连续的。所以，问题就变成了计算长度为 n - k 的连续子数组的最小值。

注意的三个点：a. k==n的时候，全部卡牌都要拿走，直接返回；b. 题目求的是最大值，最大值 = 总和-最小值，我们应该求的最小值。 c.答案返回的时候也要注意。

```python
class Solution:
    def maxScore(self, cardPoints: List[int], k: int) -> int:
        # 将题目要求转换成 求 长度为 n- k 的最大子数组的和
        n = len(cardPoints)
        if k>n:
            return 0
        if k==n:
            return sum(cardPoints)
        ans = inf
        tmp = 0
        for right, x in enumerate(cardPoints):
            # 右端点进入窗口
            tmp += x

            # 计算左端点位置(窗口长度n-k)
            left = right - (n-k) + 1
            if left < 0:
                continue
            
            # 更新相关统计量
            ans = min(ans, tmp)

            # 左端点离开窗口
            tmp -= cardPoints[left]

        return sum(cardPoints) - ans
```

### NO.1052 爱生气的书店老板

【分析】这个题要特殊一点

```python
class Solution:
    def maxSatisfied(self, customers: list[int], grumpy: list[int], minutes: int) -> int:
        ans = 0
        s = 0
        tmp = 0
        for right, x in enumerate(customers):
            # 1. 右端点进入窗口
            if grumpy[right] == 0:
                ans += x
            else:
                tmp += x
            
            # 2. 计算左端点位置
            left = right - minutes + 1
            if left < 0:
                continue
            
            # 3. 更新统计量
            s = max(s, tmp)

            # 4. 左端点离开窗口
            if grumpy[left] == 1:
                tmp -= customers[left]
            
        return ans + s
```

