# leetcode_75
leetcode 75 codes (python)
# A.Array / String
# 1.Merge Strings Alternately
    class Solution:
    def mergeAlternately(self, word1: str, word2: str) -> str:
        res = []
        for i in range(max(len(word1), len(word2))):
            if i < len(word1): res.append(word1[i])
            if i < len(word2): res.append(word2[i])
        return "".join(res)
# 2.Greatest Common Divisor of Strings
    class Solution:
    def gcdOfStrings(self, str1: str, str2: str) -> str:
        from math import gcd
        return str1[:gcd(len(str1), len(str2))] if str1 + str2 == str2 + str1 else ""    
# 3.Kids With the Greatest Number of Candies
    class Solution:
    def kidsWithCandies(self, candies, extraCandies):
        m = max(candies)
        return [c + extraCandies >= m for c in candies]
# 4.Can Place Flowers
    class Solution:
    def canPlaceFlowers(self, flowerbed, n):
        for i in range(len(flowerbed)):
            if flowerbed[i] == 0 and \
               (i == 0 or flowerbed[i-1] == 0) and \
               (i == len(flowerbed)-1 or flowerbed[i+1] == 0):
                flowerbed[i] = 1
                n -= 1
                if n == 0: return True
        return n <= 0
# 5.Reverse Vowels of a String
    class Solution:
    def reverseVowels(self, s: str) -> str:
        v = set("aeiouAEIOU")
        s = list(s)
        l, r = 0, len(s) - 1
            
	    while l < r:
            if s[l] not in v: l += 1
            elif s[r] not in v: r -= 1
            else:
                s[l], s[r] = s[r], s[l]
                l += 1; r -= 1
                
        return "".join(s)
# 6.Reverse Words in a String
    class Solution:
    def reverseWords(self, s: str) -> str:
        return " ".join(s.split()[::-1])
# 7.Product of Array Except Self
    class Solution:
    def productExceptSelf(self, nums):
        n = len(nums)
        res = [1] * n
        
        left = 1
        for i in range(n):
            res[i] = left
            left *= nums[i]
        
        right = 1
        for i in range(n - 1, -1, -1):
            res[i] *= right
            right *= nums[i]
        
        return res
# 8.Increasing Triplet Subsequence
    class Solution:
    def increasingTriplet(self, nums):
        first = second = float('inf')
        
        for n in nums:
            if n <= first:
                first = n
            elif n <= second:
                second = n
            else:
                return True
        return False
# 9.String Compression
    class Solution:
    def compress(self, chars):
        k = i = 0
        n = len(chars)
        
        while i < n:
            j = i
            while j < n and chars[j] == chars[i]:
                j += 1
            
            chars[k] = chars[i]
            k += 1
            
            cnt = j - i
            if cnt > 1:
                for c in str(cnt):
                    chars[k] = c
                    k += 1
            
            i = j
        
        return k
# B.Two Pointers
# 10.Move Zeroes
     class Solution:
    def moveZeroes(self, nums):
        k = 0
        for i in range(len(nums)):
            if nums[i] != 0:
                nums[k] = nums[i]
                k += 1
        for i in range(k, len(nums)):
            nums[i] = 0
# 11.Is Subsequence
     class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = 0
        for c in t:
            if i < len(s) and s[i] == c:
                i += 1
        return i == len(s)
# 12.Container With Most Water
     class Solution:
    def maxArea(self, height):
        l, r = 0, len(height) - 1
        ans = 0
        
        while l < r:
            ans = max(ans, min(height[l], height[r]) * (r - l))
            if height[l] < height[r]:
                l += 1
            else:
                r -= 1
        
        return ans
# 13.Max Number of K-Sum Pairs
     class Solution:
    def maxOperations(self, nums, k):
        from collections import defaultdict
        cnt = defaultdict(int)
        ans = 0
        
        for n in nums:
            if cnt[k - n] > 0:
                ans += 1
                cnt[k - n] -= 1
            else:
                cnt[n] += 1
        
        return ans
# C.Sliding Window
# 14.Maximum Average Subarray I
     class Solution:
    def findMaxAverage(self, nums, k):
        s = sum(nums[:k])
        mx = s
        
        for i in range(k, len(nums)):
            s += nums[i] - nums[i - k]
            mx = max(mx, s)
        
        return mx / k
# 15.Maximum Number of Vowels in a Substring of Given Length
     class Solution:
    def maxVowels(self, s: str, k: int) -> int:
        v = set("aeiou")
        cur = sum(c in v for c in s[:k])
        ans = cur
        
        for i in range(k, len(s)):
            cur += (s[i] in v) - (s[i - k] in v)
            ans = max(ans, cur)
            if ans == k: break
        
        return ans
# 16.Max Consecutive Ones III
     class Solution:
    def longestOnes(self, nums, k):
        l = zeros = ans = 0
        
        for r in range(len(nums)):
            if nums[r] == 0:
                zeros += 1
            
            while zeros > k:
                if nums[l] == 0:
                    zeros -= 1
                l += 1
            
            ans = max(ans, r - l + 1)
        
        return ans
# 17.Longest Subarray of 1's After Deleting One Element
     class Solution:
    def longestSubarray(self, nums):
        l = zeros = ans = 0
        
        for r in range(len(nums)):
            if nums[r] == 0:
                zeros += 1
            
            while zeros > 1:
                if nums[l] == 0:
                    zeros -= 1
                l += 1
            
            ans = max(ans, r - l)
        
        return ans
# D.Prefix Sum
# 18.Find the Highest Altitude
     class Solution:
    def largestAltitude(self, gain):
        cur = mx = 0
        for g in gain:
            cur += g
            mx = max(mx, cur)
        return mx
# 19.Find Pivot Index
     class Solution:
    def pivotIndex(self, nums):
        total = sum(nums)
        left = 0
        
        for i, n in enumerate(nums):
            if left == total - left - n:
                return i
            left += n
        
        return -1
# E.Hash Map / Set
# 20.Find the Difference of Two Arrays
     class Solution:
    def findDifference(self, nums1, nums2):
        return [list(set(nums1) - set(nums2)), list(set(nums2) - set(nums1))]
# 21.Unique Number of Occurrences
     from collections import Counter
      class Solution:
     def uniqueOccurrences(self, arr: List[int]) -> bool:
        counts = Counter(arr)
        return len(counts.values()) == len(set(counts.values()))
# 22.Determine if Two Strings Are Close
     class Solution:
    def closeStrings(self, word1: str, word2: str) -> bool:
        from collections import Counter
        
        c1, c2 = Counter(word1), Counter(word2)
        return set(c1.keys()) == set(c2.keys()) and sorted(c1.values()) == sorted(c2.values())
# 23.Equal Row and Column Pairs
     class Solution:
    def equalPairs(self, grid):
        from collections import Counter
        
        rows = Counter(tuple(r) for r in grid)
        ans = 0
        
        for c in zip(*grid):
            ans += rows[c]
        
        return ans
# F.Stack
# 24.Removing Stars From a String
     class Solution:
    def removeStars(self, s: str) -> str:
        st = []
        for c in s:
            if c == '*':
                st.pop()
            else:
                st.append(c)
        return "".join(st)
# 25.Asteroid Collision
     class Solution:
    def asteroidCollision(self, asteroids):
        st = []
        for a in asteroids:
            alive = True
            while alive and st and st[-1] > 0 and a < 0:
                if st[-1] < -a:
                    st.pop()
                elif st[-1] == -a:
                    st.pop()
                    alive = False
                else:
                    alive = False
            if alive:
                st.append(a)
        return st
# 26.Decode String
     class Solution:
    def decodeString(self, s: str) -> str:
        st = []
        cur = ""
        k = 0
        
        for c in s:
            if c.isdigit():
                k = k * 10 + int(c)
            elif c == '[':
                st.append((cur, k))
                cur, k = "", 0
            elif c == ']':
                prev, cnt = st.pop()
                cur = prev + cur * cnt
            else:
                cur += c
        
        return cur
# G.Queue
# 27.Number of Recent Calls
     from collections import deque

    class RecentCounter:

    def __init__(self):
        self.q = deque()

    def ping(self, t: int) -> int:
        self.q.append(t)
        while self.q[0] < t - 3000:
            self.q.popleft()
        return len(self.q)
# 28.Dota2 Senate
     from collections import deque
     class Solution:
    def predictPartyVictory(self, senate: str) -> str:
        rq, dq = deque(), deque()
        n = len(senate)
        
        for i, c in enumerate(senate):
            if c == 'R':
                rq.append(i)
            else:
                dq.append(i)
        
        while rq and dq:
            r, d = rq.popleft(), dq.popleft()
            if r < d:
                rq.append(r + n)
            else:
                dq.append(d + n)
        
        return "Radiant" if rq else "Dire"
# H.Linked List
# 29.Delete the Middle Node of a Linked List
     class Solution:
    def deleteMiddle(self, head):
        if not head or not head.next:
            return None
        
        slow = fast = head
        prev = None
        
        while fast and fast.next:
            prev = slow
            slow = slow.next
            fast = fast.next.next
        
        prev.next = slow.next
        return head
# 30.Odd Even Linked List
     class Solution:
    def oddEvenList(self, head):
        if not head or not head.next:
            return head
        
        odd = head
        even = head.next
        evenHead = even
        
        while even and even.next:
            odd.next = even.next
            odd = odd.next
            even.next = odd.next
            even = even.next
        
        odd.next = evenHead
        return head
# 31.Reverse Linked List
     class Solution:
    def reverseList(self, head):
        prev = None
        curr = head
        
        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt
        
        return prev
# 32.Maximum Twin Sum of a Linked List
     class Solution:
    def pairSum(self, head):
        # find middle
        slow = fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        
        # reverse second half
        prev = None
        cur = slow
        while cur:
            nxt = cur.next
            cur.next = prev
            prev = cur
            cur = nxt
        
        # compute max twin sum
        ans = 0
        left, right = head, prev
        while right:
            ans = max(ans, left.val + right.val)
            left = left.next
            right = right.next
        
        return ans
# I.Binary Tree - DFS
# 33.Maximum Depth of Binary Tree
     class Solution:
    def maxDepth(self, root):
        if not root:
            return 0
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
# 34.Leaf-Similar Trees
     class Solution:
    def leafSimilar(self, root1, root2):
        def dfs(node, leaves):
            if not node:
                return
            if not node.left and not node.right:
                leaves.append(node.val)
            dfs(node.left, leaves)
            dfs(node.right, leaves)
        
        l1, l2 = [], []
        dfs(root1, l1)
        dfs(root2, l2)
        return l1 == l2
# 35.Count Good Nodes in Binary Tree
     class Solution:
    def goodNodes(self, root):
        def dfs(node, mx):
            if not node:
                return 0
            good = 1 if node.val >= mx else 0
            mx = max(mx, node.val)
            return good + dfs(node.left, mx) + dfs(node.right, mx)
        
        return dfs(root, root.val)
# 36.Path Sum III
     class Solution:
    def pathSum(self, root, targetSum):
        from collections import defaultdict
        
        cnt = defaultdict(int)
        cnt[0] = 1  # base: sum 0 before starting
        
        def dfs(node, cur):
            if not node:
                return 0
            
            cur += node.val
            res = cnt[cur - targetSum]
            
            cnt[cur] += 1
            res += dfs(node.left, cur)
            res += dfs(node.right, cur)
            cnt[cur] -= 1  # backtrack
            
            return res
        
        return dfs(root, 0)
# 37.Longest ZigZag Path in a Binary Tree
     class Solution:
    def longestZigZag(self, root):
        self.ans = 0
        
        def dfs(node, direction, length):
            if not node:
                return
            
            self.ans = max(self.ans, length)
            
            if direction == 0:  # last move was left, now go right
                dfs(node.right, 1, length + 1)
                dfs(node.left, 0, 1)
            else:              # last move was right, now go left
                dfs(node.left, 0, length + 1)
                dfs(node.right, 1, 1)
        
        # start from root, both directions possible
        dfs(root.left, 0, 1)
        dfs(root.right, 1, 1)
        
        return self.ans
# 38.Lowest Common Ancestor of a Binary Tree
     class Solution:
    def lowestCommonAncestor(self, root, p, q):
        if not root or root == p or root == q:
            return root
        
        left = self.lowestCommonAncestor(root.left, p, q)
        right = self.lowestCommonAncestor(root.right, p, q)
        
        if left and right:
            return root
        return left or right
# J.Binary Tree - BFS
# 39.Binary Tree Right Side View
     class Solution:
    def rightSideView(self, root):
        res = []
        
        def dfs(node, depth):
            if not node:
                return
            if depth == len(res):
                res.append(node.val)
            dfs(node.right, depth + 1)
            dfs(node.left, depth + 1)
        
        dfs(root, 0)
        return res
# 40.Maximum Level Sum of a Binary Tree
     from collections import deque
      class Solution:
    def maxLevelSum(self, root):
        q = deque([root])
        level = 1
        best_level = 1
        best_sum = float('-inf')
        
        while q:
            cur_sum = 0
            for _ in range(len(q)):
                node = q.popleft()
                cur_sum += node.val
                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)
            
            if cur_sum > best_sum:
                best_sum = cur_sum
                best_level = level
            
            level += 1
        
        return best_level
# K.Binary Search Tree
# 41.Search in a Binary Search Tree
     class Solution:
    def searchBST(self, root, val):
        while root:
            if root.val == val:
                return root
            root = root.left if val < root.val else root.right
        return None
# 42.Delete Node in a BST
     class Solution:
    def deleteNode(self, root, key):
        if not root:
            return None
        
        if key < root.val:
            root.left = self.deleteNode(root.left, key)
        elif key > root.val:
            root.right = self.deleteNode(root.right, key)
        else:
            # node found
            if not root.left:
                return root.right
            if not root.right:
                return root.left
            
            # find inorder successor (min in right subtree)
            cur = root.right
            while cur.left:
                cur = cur.left
            
            root.val = cur.val
            root.right = self.deleteNode(root.right, cur.val)
        
        return root
# L.Graphs - DFS
# 43.Keys and Rooms
     class Solution:
    def canVisitAllRooms(self, rooms):
        visited = set()
        
        def dfs(room):
            if room in visited:
                return
            visited.add(room)
            for key in rooms[room]:
                dfs(key)
        
        dfs(0)
        return len(visited) == len(rooms)
# 44.Number of Provinces
     class Solution:
    def findCircleNum(self, isConnected):
        n = len(isConnected)
        visited = [False] * n
        
        def dfs(i):
            for j in range(n):
                if isConnected[i][j] and not visited[j]:
                    visited[j] = True
                    dfs(j)
        
        provinces = 0
        for i in range(n):
            if not visited[i]:
                visited[i] = True
                dfs(i)
                provinces += 1
        
        return provinces
# 45.Reorder Routes to Make All Paths Lead to the City Zero
     class Solution:
    def minReorder(self, n, connections):
        g = [[] for _ in range(n)]
        for a, b in connections:
            g[a].append((b, 1))
            g[b].append((a, 0))
        
        seen = [0]*n
        def dfs(u):
            seen[u] = 1
            return sum(c + dfs(v) for v, c in g[u] if not seen[v])
        
        return dfs(0)
# 46.Evaluate Division
     class Solution:
    def calcEquation(self, equations, values, queries):
        from collections import defaultdict
        
        g = defaultdict(dict)
        for (a, b), v in zip(equations, values):
            g[a][b] = v
            g[b][a] = 1 / v
        
        def dfs(a, b, seen):
            if a not in g: return -1
            if b in g[a]: return g[a][b]
            for x in g[a]:
                if x not in seen:
                    seen.add(x)
                    r = dfs(x, b, seen)
                    if r != -1: return g[a][x] * r
            return -1
        
        return [1 if a == b and a in g else dfs(a, b, {a}) for a, b in queries]
# M.Graphs - BFS
# 47.Nearest Exit from Entrance in Maze
     from collections import deque
     class Solution:
    def nearestExit(self, maze, entrance):
        m, n = len(maze), len(maze[0])
        q = deque([(entrance[0], entrance[1], 0)])
        maze[entrance[0]][entrance[1]] = '+'
        
        while q:
            r, c, d = q.popleft()
            for x, y in [(r+1,c),(r-1,c),(r,c+1),(r,c-1)]:
                if 0 <= x < m and 0 <= y < n and maze[x][y] == '.':
                    if x in (0, m-1) or y in (0, n-1):
                        return d + 1
                    maze[x][y] = '+'
                    q.append((x, y, d + 1))
        return -1
# 48.Rotting Oranges
     from collections import deque
     class Solution:
    def orangesRotting(self, grid):
        m, n = len(grid), len(grid[0])
        q, fresh = deque(), 0
        
        for i in range(m):
            for j in range(n):
                if grid[i][j] == 2:
                    q.append((i, j))
                elif grid[i][j] == 1:
                    fresh += 1
        
        minutes = 0
        while q and fresh:
            for _ in range(len(q)):
                r, c = q.popleft()
                for x, y in [(r+1,c),(r-1,c),(r,c+1),(r,c-1)]:
                    if 0 <= x < m and 0 <= y < n and grid[x][y] == 1:
                        grid[x][y] = 2
                        fresh -= 1
                        q.append((x, y))
            minutes += 1
        
        return minutes if fresh == 0 else -1
# N.Heap / Priority Queue
# 49.Kth Largest Element in an Array
     import heapq
      class Solution:
    def findKthLargest(self, nums, k):
        return heapq.nlargest(k, nums)[-1]  
# 50.Smallest Number in Infinite Set
     import heapq
      class SmallestInfiniteSet:
    def __init__(self):
        self.cur = 1
        self.h = []
        self.seen = set()

    def popSmallest(self):
        if self.h:
            x = heapq.heappop(self.h)
            self.seen.remove(x)
            return x
        self.cur += 1
        return self.cur - 1

    def addBack(self, num):
        if num < self.cur and num not in self.seen:
            heapq.heappush(self.h, num)
            self.seen.add(num)
# 51.Maximum Subsequence Score
     import heapq
      class Solution:
    def maxScore(self, nums1, nums2, k):
        pairs = sorted(zip(nums2, nums1), reverse=True)
        h, s, ans = [], 0, 0
        
        for mn, v in pairs:
            heapq.heappush(h, v)
            s += v
            if len(h) > k:
                s -= heapq.heappop(h)
            if len(h) == k:
                ans = max(ans, s * mn)
        
        return ans
# 52.Total Cost to Hire K Workers
     import heapq
      class Solution:
    def totalCost(self, costs, k, candidates):
        l, r = 0, len(costs) - 1
        h1, h2 = [], []
        ans = 0
        
        for _ in range(k):
            while l <= r and len(h1) < candidates:
                heapq.heappush(h1, costs[l]); l += 1
            while l <= r and len(h2) < candidates:
                heapq.heappush(h2, costs[r]); r -= 1
            
            if not h2 or (h1 and h1[0] <= h2[0]):
                ans += heapq.heappop(h1)
            else:
                ans += heapq.heappop(h2)
        
        return ans
# O.Binary Search
# 53.Guess Number Higher or Lower
     class Solution:
    def guessNumber(self, n):
        l, r = 1, n
        while l <= r:
            m = (l + r) // 2
            g = guess(m)
            if g == 0: return m
            if g < 0: r = m - 1
            else: l = m + 1
# 54.Successful Pairs of Spells and Potions
     import bisect
      class Solution:
    def successfulPairs(self, spells, potions, success):
        potions.sort()
        m = len(potions)
        return [m - bisect.bisect_left(potions, (success + s - 1) // s) for s in spells]
# 55.Find Peak Element
     class Solution:
    def findPeakElement(self, nums):
        l, r = 0, len(nums) - 1
        while l < r:
            m = (l + r) // 2
            if nums[m] > nums[m + 1]:
                r = m
            else:
                l = m + 1
        return l
# 56.Koko Eating Bananas
     class Solution:
    def minEatingSpeed(self, piles, h):
        l, r = 1, max(piles)
        while l < r:
            m = (l + r) // 2
            if sum((p + m - 1) // m for p in piles) <= h:
                r = m
            else:
                l = m + 1
        return l
# P.Backtracking
# 57.Letter Combinations of a Phone Number
     class Solution:
    def letterCombinations(self, digits):
        if not digits: return []
        m = {'2':'abc','3':'def','4':'ghi','5':'jkl',
             '6':'mno','7':'pqrs','8':'tuv','9':'wxyz'}
        res = ['']
        for d in digits:
            res = [p + c for p in res for c in m[d]]
        return res
# 58.Combination Sum III
     class Solution:
    def combinationSum3(self, k, n):
        res = []
        
        def dfs(start, k, n, path):
            if k == 0 and n == 0:
                res.append(path)
                return
            if k == 0 or n < 0:
                return
            for i in range(start, 10):
                dfs(i + 1, k - 1, n - i, path + [i])
        
        dfs(1, k, n, [])
        return res
# Q.DP - 1D
# 59.N-th Tribonacci Number
     class Solution:
    def tribonacci(self, n):
        a, b, c = 0, 1, 1
        for _ in range(n):
            a, b, c = b, c, a + b + c
        return a
# 60.Min Cost Climbing Stairs
     class Solution:
    def minCostClimbingStairs(self, cost):
        a = b = 0
        for c in cost:
            a, b = b, min(a, b) + c
        return min(a, b)
# 61.House Robber
     class Solution:
    def rob(self, nums):
        a = b = 0
        for n in nums:
            a, b = b, max(b, a + n)
        return b
# 62.Domino and Tromino Tiling
     class Solution:
    def numTilings(self, n):
        MOD = 10**9 + 7
        if n < 3:
            return n
        
        a, b, c = 1, 1, 2   # dp[0], dp[1], dp[2]
        for _ in range(3, n + 1):
            a, b, c = b, c, (2 * c + a) % MOD
        return c
# R.DP - Multidimensional
# 63.Unique Paths
     import math
      class Solution:
    def uniquePaths(self, m, n):
        return math.comb(m + n - 2, m - 1)
# 64.Longest Common Subsequence
     class Solution:
    def longestCommonSubsequence(self, t1, t2):
        dp = [0] * (len(t2) + 1)
        for c in t1:
            prev = 0
            for j in range(len(t2)):
                cur = dp[j + 1]
                if c == t2[j]:
                    dp[j + 1] = prev + 1
                else:
                    dp[j + 1] = max(dp[j + 1], dp[j])
                prev = cur
        return dp[-1]
# 65.Best Time to Buy and Sell Stock with Transaction Fee
     class Solution:
    def maxProfit(self, prices, fee):
        buy, sell = -prices[0], 0
        for p in prices[1:]:
            buy = max(buy, sell - p)
            sell = max(sell, buy + p - fee)
        return sell
# 66.Edit Distance
     class Solution:
    def minDistance(self, w1, w2):
        dp = list(range(len(w2) + 1))
        for i, c1 in enumerate(w1, 1):
            prev = dp[0]
            dp[0] = i
            for j, c2 in enumerate(w2, 1):
                cur = dp[j]
                dp[j] = prev if c1 == c2 else 1 + min(prev, dp[j], dp[j-1])
                prev = cur
        return dp[-1]
# S.Bit Manipulation
# 67.Counting Bits
     class Solution:
    def countBits(self, n):
        return [bin(i).count('1') for i in range(n + 1)]
# 68.Single Number
     class Solution:
    def singleNumber(self, nums):
        x = 0
        for n in nums:
            x ^= n
        return x
# 69.Minimum Flips to Make a OR b Equal to c
     class Solution:
    def minFlips(self, a, b, c):
        ans = 0
        while a or b or c:
            A, B, C = a & 1, b & 1, c & 1
            if C == 0:
                ans += A + B
            else:
                ans += 1 if A == 0 and B == 0 else 0
            a >>= 1
            b >>= 1
            c >>= 1
        return ans
# T.Trie
# 70.Implement Trie (Prefix Tree)
     class Trie:
    def __init__(self):
        self.t = {}

    def insert(self, word):
        cur = self.t
        for c in word:
            cur = cur.setdefault(c, {})
        cur['#'] = True

    def search(self, word):
        cur = self.t
        for c in word:
            if c not in cur:
                return False
            cur = cur[c]
        return '#' in cur

    def startsWith(self, prefix):
        cur = self.t
        for c in prefix:
            if c not in cur:
                return False
            cur = cur[c]
        return True
# 71.Search Suggestions System
     import bisect
      class Solution:
    def suggestedProducts(self, products, searchWord):
        products.sort()
        res, pref, i = [], "", 0
        
        for c in searchWord:
            pref += c
            i = bisect.bisect_left(products, pref, i)
            res.append([p for p in products[i:i+3] if p.startswith(pref)])
        
        return res
# U.Intervals
# 72.Non-overlapping Intervals
     class Solution:
    def eraseOverlapIntervals(self, intervals):
        intervals.sort(key=lambda x: x[1])
        end = float('-inf')
        remove = 0
        
        for s, e in intervals:
            if s >= end:
                end = e
            else:
                remove += 1
        
        return remove
# 73.Minimum Number of Arrows to Burst Balloons
     class Solution:
    def findMinArrowShots(self, points):
        points.sort(key=lambda x: x[1])
        arrows = 0
        end = float('-inf')
        
        for s, e in points:
            if s > end:
                arrows += 1
                end = e
        return arrows
# V.Monotonic Stack
# 74.Daily Temperatures
     class Solution:
    def dailyTemperatures(self, t):
        res = [0]*len(t)
        st = []
        for i, x in enumerate(t):
            while st and t[st[-1]] < x:
                j = st.pop()
                res[j] = i - j
            st.append(i)
        return res
# 75.Online Stock Span
     class StockSpanner:
    def __init__(self):
        self.st = []  # (price, span)

    def next(self, price):
        span = 1
        while self.st and self.st[-1][0] <= price:
            span += self.st.pop()[1]
        self.st.append((price, span))
        return span
# khatam tata bye bye goodbye!!!
