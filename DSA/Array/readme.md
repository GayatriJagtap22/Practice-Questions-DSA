Q. -----------       TRAPPING RAINWATER        ------------


To solve this question we used two pointer approach : first starts from left & second starts with n - 1                        // answer should be 9
<img width="361" height="382" alt="image" src="https://github.com/user-attachments/assets/65f35357-1588-4790-b825-804c8c293bbd" />

parameters used: left = 0, right = n - 1, answer = 0, leftmax = 0,  rightmax = 0;
both loop works till left < right , & to find both ends         leftmax =  max(leftmax , height[l]);  ,     rightmax = max(rightmax, height[r]);

after calculating leftmax & rightmax,   compare them & get the smallest value , which will be deciding factor

if leftmax < rightmax  --> calculate the watertrap according to leftmax :  (for 4 -> 2 + 4 + 1 + 2 = 9)
& add condition for leftmax that if leftmax is less then ,  ans += (leftmax - height[l])              // gives capacity of trapped water for each part
& increase index to l++;

if rightmax < leftmax --> calculate the watertrap according to rightmax :  (for 5 -> 3 + 2 + 5 + 3 = 13)
& add condition for rightmax that if rightmax is less then ,  ans += (rightmax - height[r])              // gives capacity of trapped water for each part
& decrease index to r--;



Q.  ---------------     SLIDING WINDOW MAX VALUE    -------------------------


<img width="627" height="407" alt="image" src="https://github.com/user-attachments/assets/406dde5d-eea2-41b9-bcc2-ecf2472425c9" />

for this question , k is given & we need to create window of k size & traverse it in forward direction..
for each frame of k size , we have to return max value in frame and add it to new ans array  which gives ---> [3,3,5,5,6,7]


