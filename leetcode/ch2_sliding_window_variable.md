### 引言

不定长滑动窗口主要分为三类：求最长子数组，求最短子数组，求子数组个数。

注：滑动窗口相当于在维护一个**队列**。右指针的移动可以视作**入队**，左指针的移动可以视作**出队**。

**一定要形成一套自己的模板**



### 2.1 越短越合法/求最长/最大

##### NO.3 无重复字符的最长子串

【分析】关键是怎么判断是否有重复字符，可以用一个hash表来记录字符出现的次数

​		维护一个窗口，窗口内的元素不重复，所以只可能是右端点右的时候，新进来的那个元素，让窗口内的元素发生了重复，因此不断右移左端点（因为不知道和新加入元素重复的元素在窗口的那哪个位置，至少不能确定是 left 所在位置），直到没有发生重复位置。

​		用一个Conuter来记录窗口内元素的出现次数

​		去重是用 `while` 不是 `if` , 因为，在不定长滑动窗口中，重复的那个字符可能并不在最左边（比如窗口为 `"pww"` 时，最左边是 `'p'`，重复的是 `'w'`），只缩 1 步踢掉 `'p'` 后，窗口里依然有两个 `'w'`。所以要用 `while`, 让左端点**持续向右收缩**，直到窗口内彻底不再有重复字符为止。

时间复杂度：O(n)

空间复杂度：O(1)  # 因为题目的字符由英文字母，数字，符号和空格组成，这是有限的，O(128)

```python
class Solution(object):
    def lengthOfLongestSubstring(self, s):
        """
        :type s: str
        :rtype: int
        """
        ans = 0
        cnt = Counter()  # hashmap key:char value:int
        left = 0
        for right,c in enumerate(s): # 找到以 right 为右端点的最长无重复子串
            # 1. 右端点进入窗口
            cnt[c] += 1

            # 2. 根据条件移动左端点，缩小窗口
            while cnt[c] > 1: # 如果有重复的，左端点右移(保证以 right 为右端点的都是无重复的，这一步是去重)
                cnt[s[left]] -= 1
                left += 1
            
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return ans
```

##### NO.3090 每个字符最多出现两次的最长子字符串

【分析】和 NO.3 一模一样的套路

```python
class Solution:
    def maximumLengthSubstring(self, s: str) -> int:
        ans = 0
        cnt = Counter()
        left = 0
        for right, x in enumerate(s):
            # 1. 右端点加入窗口
            cnt[x] += 1

            # 2. 根据条件移动左端点，不断缩小窗口
            while cnt[x] > 2:
                cnt[s[left]] -= 1
                left += 1
            
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return ans
```

##### NO.1493 删掉一个元素以后全为 1 的最长子数组

【分析】本题的关键是对题目信息进行转换：寻找一个最多包含 1 个 `0` 的最长连续子数组。 因此最后再返回答案的时候，需要 -1， 这是减掉这个最长连续子数组中的那个 0 （即使数组元素全1，也必须 - 1， 因为题目要求必须删除一个元素）

```python
class Solution:
    def longestSubarray(self, nums: list[int]) -> int:
        ans = 0
        left = 0
        cnt = 0
        for right, x in enumerate(nums):
            # 1. 右端点加入窗口
            if x == 0:
                cnt += 1
            
            # 2. 根据条件移动左端点，缩小窗口
            while cnt > 1:
                if nums[left] == 0:
                    cnt -= 1
                left += 1

            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return ans - 1
```

##### NO.3634 使数组平衡的最少移除数目

【分析】本题的关键是对题目信息进行转换：删除最少的元素，让数组平衡。可以转换成：寻找最多能够保留多少个元素，使得最大值不超过最小值的 k 倍。

同时，因为涉及最大最小值，可以先对原数组进行一个排序，排序后，最小值一定是nums[left], 最大值一定是nums[right]。

对于转换了题目要求的做法，一定要注意返回值是否要修改

```python
class Solution:
    def minRemoval(self, nums: List[int], k: int) -> int:
        nums.sort()
        ans = 0
        left = 0
        for right, x in enumerate(nums):
            # 1. 右端点加入窗口（这里不必做任何动作）
            # 2. 根据条件不断移动左窗口
            while nums[left] * k < x:
                left += 1
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return len(nums) - ans  # 题目要求的是最小删除的元素的个数，我们这里求的是最多保留的元素的个数
```

##### NO.1208 尽可能是字符串相等

【分析】本题主要是要注意语法，利用 ord() 获得字符的 ASCII 码值

```python
class Solution:
    def equalSubstring(self, s: str, t: str, maxCost: int) -> int:
        ans = 0
        left = 0
        cost = 0
        for right, c in enumerate(s):
            # 1. 右端点进入窗口
            cost += abs(ord(c) - ord(t[right]))
            # 2. 不断移动左端点，缩小窗口
            while cost > maxCost:
                cost -= abs(ord(s[left]) - ord(t[left]))
                left += 1
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return ans
```

##### NO.904 水果成篮

【分析】本题重要的是要对题目的要求进行转换，求：至多只包含两种不同数字的子数组的最大长度

注意 `cnt  = Counter()`, `sum(cnt)` 返回的是键的和而不是值的和。`sum(cnt.values()` 才是统计值的和。

```python
class Solution:
    def totalFruit(self, fruits: list[int]) -> int:
        # 题目要求，只能装两个类型的水果
        # 转换成，至多只包含两种不同子数组的最大长度
        ans = 0
        cnt = Counter()
        left = 0

        for right, x in enumerate(fruits):
            # 1. 右端点进入窗口
            cnt[x] += 1
            # 2. 根据条件移动左端点，不断缩小窗口
            while len(cnt) > 2:
                out = fruits[left]
                cnt[out] -= 1
                if cnt[out] == 0:
                    del cnt[out]
                left += 1
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)  # 这里用 sum(cnt)是错的
        return ans
```

##### NO.1695 删除子数组的最大得分

【分析】本题 就是要 `sum(cnt)` ，求键的和， 和 NO.904 不同；但是 sum(cnt)的时间复杂度很高。这里新增一个统计量  s 

```python
class Solution:
    def maximumUniqueSubarray(self, nums: List[int]) -> int:
        # 题目要求可以转换成：求不含重复数字的最长子数组的和
        ans = 0
        left = 0
        cnt = Counter()
        s = 0
        for right, x in enumerate(nums):
            # 1. 右端点进入窗口
            cnt[x] += 1
            s += x
            # 2. 根据条件不断移动左端点，缩小窗口
            while cnt[x] > 1:
                out = nums[left]
                cnt[out] -= 1
                if cnt[out] == 0:
                    del cnt[out]
                s -= out
                left += 1
            # 3. 更新相关统计量
            ans = max(ans, s)
        return ans
```

方法2：因为窗口内不允许出现重复元素，所以可以用更轻量的 `set()` 代替 `Counter()` ;只要准备入窗的 `x` 已经在集合里，就先不断把左端点踢出集合，直到 `x` 不冲突再放进来：

```python
class Solution:
    def maximumUniqueSubarray(self, nums: List[int]) -> int:
        ans = 0
        s = 0
        left = 0
        st = set()
        for x in nums:
            while x in st:
                st.remove(nums[left])
                s -= nums[left]
                left += 1
            st.add(x)
            s += x
            ans = max(ans, s)
        return ans
```

##### NO.2958 最多 K 个重复元素的最长子数组

```python
class Solution:
    def maxSubarrayLength(self, nums: List[int], k: int) -> int:
        ans = 0
        cnt = Counter()
        left = 0
        for right, x in enumerate(nums):
            # 1. 右端点进入窗口
            cnt[x] += 1
            # 2. 根据条件不断移动左端点，缩小窗口
            while cnt[x] > k:
                out = nums[left]
                cnt[out] -= 1
                left += 1
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return ans
```

##### NO.2024 考试的最大困扰度

【分析】本题要学会对题目进行转换，要充分理解题目的含义

我们不需要真正修改字符串，只需要统计窗口中两种字符出现的次数，就可以知道需要修改多少次。

由于题目并没有要求必须全部变成 T 或者必须全部变成 F，因此我们只需要修改数量较少的那一种字符即可。所以合法的窗口条件就是 `min(cnt['T'], cnt['F']) <= k` 

```python
class Solution:
    def maxConsecutiveAnswers(self, answerKey: str, k: int) -> int:
        ans = 0
        left = 0
        cnt = Counter()

        for right, c in enumerate(answerKey):
            # 1.右端点进入窗口
            cnt[c] += 1
            # 2. 根据条件不断移动左端点，缩小窗口
            while min(cnt['T'],cnt['F']) > k:
                cnt[answerKey[left]] -= 1
                left += 1
            # 3. 更新相关统计量
            ans = max(ans, right - left + 1)
        return ans
```

##### NO.1004 最大连续1的个数 III

```python
class Solution:
    def longestOnes(self, nums: list[int], k: int) -> int:
        ans = 0
        left = 0
        cnt = 0 # 统计窗口内 0 的个数
        for right, x in enumerate(nums):
            # 1. 右端点进入窗口
            if x==0:
                cnt += 1
            # 2. 根据条件不断移动左端点，缩小窗口
            while cnt > k:
                if nums[left] == 0:
                    cnt -= 1
                left += 1
            # 3. 更像相关统计量
            ans = max(ans, right - left + 1)
        return ans
```



### 2.2 越长越合法/求最短/最小

【双指针】左指针移动时，子数组的和不断减小，while条件不断从满足要求 变到 不满足要求（单调性）

##### NO.209 长度最小的子数组

【分析】注意，本题数组元素均为正数。所以右端点扩大窗口的时候，只会增加总和；左端点缩小端口的时候，只会缩小总和。

注意：最后还应该用 `if` 来进行判断，因为 while 循环在条件不满足时，会直接跳过（执行 0 次），它并不能保证走出 `while` 后 `s >= target` 一定成立。 

本题;

```python
class Solution:
    def minSubArrayLen(self, target:int, nums:List[int]) -> int:
        n = len(nums)
        ans = n + 1  # 答案至多是 n , 求最小，可以初始化成比 n 大的任意数
        s = 0   # 窗口内元素总和
        left = 0 # 窗口左端点
        # 枚举窗口右端点
        for right, x in enumerate(nums):
            # 1. 右端点加入窗口
            s += x # 当前子区间的总和

            # 2. 根据条件移动左端点
            while s - nums[left] >= target:
                s -= nums[left]
                left += 1
            
            # 3. 更新相关统计量
            if s >= target:
                ans = min(ans, right-left + 1)
        
        return ans if ans<=n else 0
```

### 2.3 求子数组个数

#### 2.3.1 越短越合法

##### NO.713 乘积小于 k 的子数组

【分析】子数组必须连续；本题数组元素均为正数，可以使用和 NO.209同样的方法解题

推导：在 `[L, R]` 下标区间内，以 `R` 为右端点的子数组的个数为 `R - L + 1.`  **（[L,R], [L+1,R], [L+2,R],...,[R, R]）**

另外，本题数组元素 >= 1, 而要求的是乘积要严格小于 k，不能取等，所以 K<=1 时，是不存在这样的子数组的

时间复杂度：O(n)		空间复杂度：O(1)

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums:List[int], k:int) -> int:
        if k<=1:
            return 0
        ans = 0
        left = 0
        prod = 1
        for right, x in enumerate(nums):
            # 1. 右端点进入窗口
            prod *= x
            # 2. 根据条件移动左端点，减小窗口
            while prod >= k:
                prod //= nums[left]
                left += 1
            # 3. 更新相关统计量（统计以 right 为结尾的合法子数组）
            if prod < k: # 可以省略这个判断条件，因为 while 结束可以保证 prod < k
                ans += right - left + 1
        return ans
```