# Partition-Array-According-to-Given-Pivot
class Solution:
    def pivotArray(self, nums: list[int], pivot: int) -> list[int]:
        n=len(nums)
        a=[]
        b=[]
        for i in range(n):
            if nums[i]<pivot:
                a.append(nums[i])
            elif nums[i]>pivot:
                b.append(nums[i])
        r=[]
        for i in range(n//2):
            r.append(a[i])
        r.append(pivot)
        for i in range(n//2):
            r.append(b[i])
        return r
        
