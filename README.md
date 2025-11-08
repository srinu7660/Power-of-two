# Power-of-two
class Solution(object):     def isPowerOfTwo(self, n):         # A power of two has exactly one '1' bit in binary representation.         # Example: 1 (1), 2 (10), 4 (100), 8 (1000)         return n > 0 and (n &amp; (n - 1)) == 0
