<h2>Groundwork</h2>
<ol>
<li>Download MapReduceClient.jar (Link: <a href="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/blob/master/MapReduceClient.jar">https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/blob/master/MapReduceClient.jar</a>)</li>
<li>Download Input_file.txt (Link: <a href="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/blob/master/input_file.txt">https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/blob/master/input_file.txt</a>)</li>
</ol>
<p>Place both files in "C:/"</p>
<h2>Hadoop Operation</h2>
<ol>
<li>Open cmd in Administrative mode and move to "C:/Hadoop-2.8.0/sbin" and start cluster</li>
</ol>
<pre><code>Start-all.cmd
</code></pre>
<p><img src="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/raw/master/img/MapReduce/start%20all.PNG" alt="start all"></p>
<ol start="2">
<li>Create an input directory in HDFS.</li>
</ol>
<pre><code>hadoop fs -mkdir /input_dir
</code></pre>
<ol start="3">
<li>Copy the input text file named input_file.txt in the input directory (input_dir)of HDFS.</li>
</ol>
<pre><code>hadoop fs -put C:/input_file.txt /input_dir
</code></pre>
<ol start="4">
<li>Verify input_file.txt available in HDFS input directory (input_dir).</li>
</ol>
<pre><code>hadoop fs -ls /input_dir/
</code></pre>
<p><img src="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/raw/master/img/MapReduce/Capture.PNG" alt="Input_file"></p>
<ol start="5">
<li>Verify content of the copied file.</li>
</ol>
<pre><code>hadoop dfs -cat /input_dir/input_file.txt
</code></pre>
<p><img src="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/raw/master/img/MapReduce/fileContent.PNG" alt="Content"></p>
<ol start="6">
<li>Run MapReduceClient.jar and also provide input and out directories.</li>
</ol>
<pre><code>hadoop jar C:/MapReduceClient.jar wordcount /input_dir /output_dir
</code></pre>
<p><img src="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/raw/master/img/MapReduce/Success.PNG" alt="Success"></p>
<ol start="7">
<li>Verify content for generated output file.</li>
</ol>
<pre><code>hadoop dfs -cat /output_dir/*
</code></pre>
<p><img src="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/raw/master/img/MapReduce/output.PNG" alt="out"></p>
<h3>Some Other usefull commands</h3>
<p>To leave Safe mode</p>
<pre><code>hadoop dfsadmin –safemode leave
</code></pre>
<p>To Delete file from HDFS directory</p>
<pre><code>hadoop fs -rm -r /iutput_dir/input_file.txt
</code></pre>
<p>To Delete directory from HDFS directory</p>
<pre><code>hadoop fs -rm -r /iutput_dir
</code></pre>
<p><img src="https://github.com/MuhammadBilalYar/HADOOP-INSTALLATION-ON-WINDOW-10/raw/master/img/MapReduce/command.PNG" alt="comm"></p>