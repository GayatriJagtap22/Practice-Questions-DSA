Q. -----------       TRAPPING RAINWATER        ------------

To solve this question we used two pointer approach : first starts from left & second starts with n - 1                        // answer should be 9
<img width="361" height="382" alt="image" src="https://github.com/user-attachments/assets/65f35357-1588-4790-b825-804c8c293bbd" />

parameters used: left = 0, right = 0, answer = 0, leftmax = 0,  rightmax = 0;
both loop works till left < right , & to find both ends         leftmax =  max(leftmax , height[l]);  ,     rightmax = max(rightmax, height[r]);

after calculating leftmax & rightmax,   compare them & get the smallest value , which will be deciding factor
if leftmax < rightmax  --> calculate the watertrap according to leftmax :  (for 4 -> 2 + 4 + 
