### **LAB ASSIGNMENT #5**
<h2>
<p>task:</p>
<p>1. Implement the Text classification with CNN model with new data set (minimum 5 classes) which is not used in class</p>
</h2>
<h2>
<p>The objectives of this lab assignment are use at least 5 classes of new data set to implement text classification and show the graphs using tensorboard.</p>
<p>The data set of comments on a restaurant is used in this lab assignment.The original data set has 2 columns, user’s rate and comment. The range of rate is 1 to 5, so I divide the data set to 5 classes according to the rate. </p>
<p>Workflow is shown below: </p>
<p>Step1: Prepare data set. Download appropriate data set and divide it into 5 classes.</p>
<p>Step2: Data preparation. In this step, data from the 5 classes should be modified and split to train and test set to fit the model. First, by reading data from the data set and set labels to get the value of x_test and y. Then, build vocabulary. Finally, generate random shuffle data, and using it to split train/test set. </p>
<p>Step3: Training. In this step, CNN model is used. In each single training step, using optimizer function to minimize loss and maximize accuracy. Then evaluate model on the test set generated in Step2.</p>
<p>Below are the screenshots, we can see in the graphs that the result is inconsistent with expectation, loss is getting bigger although accuracy is getting bigger too. For the improvement, I think there are two ways. First is using cross-validation at the step of splitting train/test set. Second is changing parameters like learning rate to make the result more accuracy. </p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/Lab5/Documentation/picture1.png" /></p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/Lab5/Documentation/picture2.png" /></p>
<h2>
<p><a href="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/tree/master/Lab5/Source">Link to the source code</a></p>
<p><a href="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/tree/master/Lab5/Documentation/report.docx">Link to the report</a></p>
</h2>

