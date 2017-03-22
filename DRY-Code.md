DRY stands for Don't Repeat Yourself and is a principal in computer science aimed at reducing repetition of information/code.

Example 1:

    public void example_one(){

      int[] array_a = {1,2,3,4,5,6,7,8,9}; 
      int sum_a = 0;
      int average_a = 0;
    
      for (int i = 0; i < array_a.length; i++){
        sum_a += array_a[i];
      }
      average_a = sum_a / array_a.length;

      int[] array_b = {2,4,6,8,10,12,14,16,18};  
      int sum_b = 0;
      int average_b = 0;
    
      for (int i = 0; i < array_a.length; i++){
        sum_b += array_b[i];
      }
      average_b = sum_b / array_b.length;  
    }

