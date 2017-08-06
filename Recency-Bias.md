# Recency Bias

One of the more unique aspects of the scouting system, recency bias provides a more intelligent average of a teams performance than a straight mean might represent. Instead of taking the mean of each data point the system weights each data point according to which match it takes place in. The weights range from 1.0 to 2.0, and after the weighted average is taken a modifier is applied to the value to bring it back to a reasonable range.

# The Algorithm Itself
Way the average is calculated can be represented by the following equation;

![f1]
 
where ![f2] is the data point to be averaged and ![f3] is the match number in which the data point was collected. The data is multiplied by 1/2 after the average is taken to bring the data back down to a normal range for match predictions. Programatically the function in the java code that handles the averaging looks more like this;
```java
public float calcRecencyBias(int[] inData){ //input an array of data
  float outData = 0.0; //define an output variable
  for(int i = 1; i <= inData.length(); i++){ //iterate over each item in the list. This is done instead of
                                             //iterating by 10 because often there are holes in the data.
    outData += (float)inData[i] * (1.0) + (i/10.0)); //Add newly calculated data to the output variable using 
                                                     //the algorithm.
  }
  return outData/20; //Return the outdata * 1/10 * 1/2, AKA divide the outdata by 20
}
```
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\sum_{i=1}^{10}((1+\frac{i}{10})\times{}a_1)}{10}\times\frac{1}{2}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=a_1
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=i
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{1}{2}


