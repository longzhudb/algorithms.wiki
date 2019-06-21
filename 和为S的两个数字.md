```
题目描述
输入一个递增排序的数组和一个数字S，在数组中查找两个数，
使得他们的和正好是S，如果有多对数字的和等于S，输出两个数的乘积最小的。
```
```java
public ArrayList<Integer> FindNumbersWithSum(int[] array, int sum) {
        int sum1 = Integer.MAX_VALUE;
        int[] num = new int[2];
        boolean has = false;
        ArrayList<Integer> list = new ArrayList<Integer>();
        HashSet<Integer> tmp = new HashSet<Integer>();
        for (int i : array) {
            tmp.add(i);
            if (tmp.contains(sum - i)) {
                has = true;
                int tmpsum = i * (sum - i);
                if (tmpsum < sum1) {
                    sum1 = tmpsum;
                    num[0] = i;
                    num[1] = sum - i;
                }
            }
        }
        if (!has) {
            return list;
        }
        if (num[0] > num[1]) {
            list.add(num[1]);
            list.add(num[0]);
        } else {
            list.add(num[0]);
            list.add(num[1]);
        }
        return list;   
}
```