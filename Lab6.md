### **LAB ASSIGNMENT #6**
<h2>
<p>task:</p>
<p>1.Implement Text classification with RNN model with new data set which is not used in class.</p>
<p>2.Implement the Text classification with LSTM model with new data set which is not used in class.</p>
<p>3.Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models for comparison) and describe, which model is best for text classification based on your results</p>
</h2>
<h2>
<p>The data set of comments on a restaurant is used in this lab assignment. </p>
<p>Workflow is shown below: </p>
<p>Step1: Prepare data set. Download appropriate data set.</p>
<p>Step2: Data preparation. In this step, data should be modified and split to train and test set to fit the model. First, by reading data from the data set and set labels to get the value of x_test and y. Then, build vocabulary. Finally, generate random shuffle data, and using it to split train/test set.</p>
<p>Step3: Training with RNN model. In this step, BasicRNN cell is used. In each single training step, using optimizer function to minimize loss and maximize accuracy. Then evaluate model on the test set generated in Step2.</p>
<p>Step4: Training with LSTM model. In this step, change the cell in Step3 to 2-layer LSTM cell. Then, by training the model to get result.</p>
<p>Step5: Compare results.</p>
</h2>
<h2>
<p>Below are the screen shots of LSTM for text classification, they show the graphs by using tensorboard. We can see that the average loss begins with 4 and comes to 1.000 at the end. Also, the average accuracy increases from 7% to 75% at the end.</p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/Lab6/documentation/picture1.png" /></p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/Lab6/documentation/picture3.png" /></p>
<p>Below are the screen shots of RNN for text classification, they show the graphs by using tensorboard. We can see that the average loss begins with 20 and comes to 7 at the end. And the average accuracy increases from 2.5% to 8.6% at the end.</p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/Lab6/documentation/picture2.png" /></p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/Lab6/documentation/picture4.png" /></p>
<p>By comparing the results, we can find that LSTM is most efficient while RNN is least. At the beginning, LSTM does a better job that its average loss starts with 4 while RNN’s starts with 20. After the training done, LSTM still does a better job than RNN. The increase of average accuracy of LSTM is much bigger than RNN. So, we can get the result that LSTM is most efficient for text classification, then CNN and the least efficient one is RNN.</p>
<p>As we learned, RNN has two main problems,long-term memory vanishes quickly and during training gradients explode/vanish easily because of depth in time. In text classification, data is too large and too long for RNN to remember. So as a result, it returns the worst result. However, LSTM solves the problems by using gating method, so it’s the most efficient model for text classification compared within CNN, RNN and LSTM.</p>

<h2>
<p><a href="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/tree/master/Lab6/source">Link to the source code</a></p>
<p><a href="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/tree/master/Lab6/documentation/report.docx">Link to the report</a></p>
</h2>

