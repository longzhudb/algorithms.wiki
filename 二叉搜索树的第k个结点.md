```
题目描述
给定一棵二叉搜索树，请找出其中的第k小的结点。
例如， （5，3，7，2，4，6，8）    中，按结点数值大小顺序第三小结点的值为4。
```
```java
public class Solution {
    int index=0; 
   TreeNode KthNode(TreeNode pRoot, int k) {
        if (pRoot == null || k == 0) {
            return null;
        }
        return KthNode1(pRoot, k);
    }

    TreeNode KthNode1(TreeNode pRoot, int k) {

        TreeNode ta=null;
        if (pRoot.left != null) {
            ta=   KthNode1(pRoot.left, k);
        }
        index++;
        if(ta==null) {
            if (k == index) {
                ta= pRoot;
            }
        }

        if (ta==null && pRoot.right != null) {
            ta= KthNode1(pRoot.right, k);
        }
        return ta;
    }
}
```