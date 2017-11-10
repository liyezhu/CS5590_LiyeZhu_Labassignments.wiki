### **ICP #2**
<h2>
<p>1. Show the graph in Tensorboard</p>
<p>I used "tensorboard --logdir='improved_graph'" command in the terminal to accomplish this task.</p>
<p>Here's the screenshoot of task1.</p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/ICP3/documentation/picture1.png" /></p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/ICP3/documentation/picture2.png" /></p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/ICP3/documentation/picture4.png" /></p>
</h2>
<h2>
<p>2. Show the embedding result in Tensorboard</p>
<p>In this task, I got a problem at first that it can't find file vocab_1000.tsv. So I looked at the path and changed the value of embedding.metadata_path to './vocab_1000.tsv'.</p>
<p>Here's the screenshoot of task2.</p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/ICP3/documentation/picture3.png" /></p>
</h2>
<h2>
<p>3. Change some parameters like Learning Rate then see the change in Loss</p>
<p>I changed the learning rate from 1.0 to 0.01. And as a result, it's shown in the graph that the curve becomes more smooth. Also, the average loss at the final step is much bigger than the previous one. </p>
<p>Here's the screenshoot of task3.</p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/ICP3/documentation/picture5.png" /></p>
<p><img src="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/blob/master/ICP3/documentation/picture6.png" /></p>
</h2>

<h2>
<p><a href="https://github.com/liyezhu/CS5590_LiyeZhu_Labassignments/tree/master/ICP3/source">Link to the source code</a></p>
</h2>

