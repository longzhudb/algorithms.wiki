```
题目描述
输入n个整数，找出其中最小的K个数。
例如输入4,5,1,6,2,7,3,8这8个数字，则最小的4个数字是1,2,3,4,。
```
```java
 public ArrayList<Integer> GetLeastNumbers_Solution(int [] input, int k) {
        ArrayList<Integer> mink=new ArrayList<Integer>();
        if(k>input.length || k<1)
        {
            return mink;
        }
   // PriorityQueue<Integer> minHeap = new PriorityQueue<Integer>(k,(i1, i2)-> {i1-i2});     
       PriorityQueue<Integer> maxHeap = new PriorityQueue<Integer>(k,new Comparator<Integer>(){
    @Override
    public int compare(Integer i1,Integer i2){
        return i2-i1;
    }
});
        for(Integer i :input)
        {
            if(maxHeap.size()<k)
            {
                maxHeap.add(i);
            }else
            {
                if(maxHeap.peek()>i)
                {
                    maxHeap.poll();
                    maxHeap.add(i);
                }
            }
  
        }
        
        while(maxHeap.size()>0)
        {
            mink.add(maxHeap.poll());
        }
          return mink;
    }
```