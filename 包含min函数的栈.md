```
题目描述
定义栈的数据结构，请在该类型中实现一个能够得到栈中所含最小元素的min函数（时间复杂度应为O（1））。
```
```java
public class Solution {
    
    Stack<Integer> s1=new Stack<Integer>();
    Stack<Integer> s2=new Stack<Integer>();
    public void push(int node) {
        s1.push(node);
        if(!s2.empty())
        {
            if(s2.peek()>node)
            {
                s2.push(node);
            }
        }else
        {
              s2.push(node);
        }
    }
    
    public void pop() {
        if(s1.peek()==s2.peek())
        {
            s1.pop();
            s2.pop();
        }else
        {
            s1.pop();
        }
    }
    
    public int top() {
       return  s1.peek();
    }
    
    public int min() {
        return s2.peek();
    }
}
```