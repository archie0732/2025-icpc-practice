# 316. Remove Duplicate Letters


```python
class Solution:
    def removeDuplicateLetters(self, s: str) -> str:
        
        last = {ch:i for i, ch in enumerate(s)}

        stack = []
        st = set()

        for i, ch in enumerate(s):
            
            if ch in st:
                continue

            while stack and last[stack[-1]] > i and stack[-1] > ch:
                st.remove(stack.pop())
            stack.append(ch)
            st.add(ch) 
        
        return "".join(stack)
                 
```
