```
题目描述
输入一个链表，输出该链表中倒数第k个结点。
```
```java
public ListNode FindKthToTail(ListNode head,int k) {
        if(head==null)
        {
            return null;
        }
      ListNode p=head;
      ListNode q=head;
      while(q!=null && k>0)
      {
              q=q.next;
              k--;   
      }
        if(q==null && k>0)
        {
            return null;
        }
        while(q!=null)
        {
           q=q.next;
           p=p.next;
        }
        return p;
    }
```