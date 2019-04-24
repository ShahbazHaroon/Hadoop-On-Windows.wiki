<h1>Hadoop Installation on Windows</h1>
<p>Hadoop 2.8.0 installation on Windows</p>
<h2>Groundwork:</h2>
<p>These softwares should be prepared to install Hadoop 2.8.0 on windows</p>
<ol>
<li>Download Hadoop 2.8.0 (Link: <a href="http://www-eu.apache.org/dist/hadoop/common/hadoop-2.8.0/hadoop-2.8.0.tar.gz" rel="nofollow">http://www-eu.apache.org/dist/hadoop/common/hadoop-2.8.0/hadoop-2.8.0.tar.gz</a> OR <a href="http://archive.apache.org/dist/hadoop/core//hadoop-2.8.0/hadoop-2.8.0.tar.gz" rel="nofollow">http://archive.apache.org/dist/hadoop/core//hadoop-2.8.0/hadoop-2.8.0.tar.gz</a>)</li>
<li>Java JDK 1.8.0.zip (Link: <a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html" rel="nofollow">http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html</a>)</li>
</ol>
<h2>Setup</h2>
<ol>
<li>Check either Java 1.8.0 is already installed on your system or not, use <strong>"Javac -version"</strong> to check.
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/JavaVersion.png" alt="java version">
</li>
<li>If Java is not installed on your system then first install java under <strong>"C:\JAVA"</strong>
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/Java.png" alt="Java setup">
</li>
<li>Extract file Hadoop 2.8.0.tar.gz or Hadoop-2.8.0.zip and place under <strong>"C:\Hadoop-2.8.0"</strong>.
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/Hadoop-2.8.0.png" alt="hadoop">
</li>
<li>Set the path <strong>HADOOP_HOME</strong> Environment variable on windows.
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/HadoopPath.png" alt="hadoop">
</li>
<li>Set the path <strong>JAVA_HOME</strong> Environment variable on windows.
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/JavaPath.png" alt="java">
</li>
<li>Next we set the <strong>Hadoop bin directory path and JAVA bin directory path</strong>.
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/binPath.png" alt="bin">
</li>
</ol>
<h2>Configuration</h2>
<ol>
<li>Edit file <strong>C:/Hadoop-2.8.0/etc/hadoop/core-site.xml</strong>, paste below xml paragraph and save this file.</li>
</ol>
<pre><code>&lt;configuration&gt;
   &lt;property&gt;
       &lt;name&gt;fs.defaultFS&lt;/name&gt;
       &lt;value&gt;hdfs://localhost:9000&lt;/value&gt;
   &lt;/property&gt;
&lt;/configuration&gt;
</code></pre>
<ol start="2">
<li>Rename "mapred-site.xml.template" to "mapred-site.xml" and edit this file <strong>C:/Hadoop-2.8.0/etc/hadoop/mapred-site.xml</strong>, paste below xml paragraph and save this file.</li>
</ol>
<pre><code>&lt;configuration&gt;
   &lt;property&gt;
       &lt;name&gt;mapreduce.framework.name&lt;/name&gt;
       &lt;value&gt;yarn&lt;/value&gt;
   &lt;/property&gt;
&lt;/configuration&gt;
</code></pre>
<ol start="3">
<li>Create folder <strong>"data"</strong> under <strong>"C:\Hadoop-2.8.0"</strong>
</li>
</ol>
<ul>
<li>Create folder  <strong>"datanode"</strong> under <strong>"C:\Hadoop-2.8.0\data"</strong>
</li>
<li>Create folder  <strong>"namenode"</strong> under <strong>"C:\Hadoop-2.8.0\data"</strong>
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/data.PNG" alt="data">
</li>
</ul>
<ol start="4">
<li>Edit file  <strong>C:\Hadoop-2.8.0/etc/hadoop/hdfs-site.xml</strong>, paste below xml paragraph and save this file.</li>
</ol>
<pre><code>&lt;configuration&gt;
   &lt;property&gt;
       &lt;name&gt;dfs.replication&lt;/name&gt;
       &lt;value&gt;1&lt;/value&gt;
   &lt;/property&gt;
   &lt;property&gt;
       &lt;name&gt;dfs.namenode.name.dir&lt;/name&gt;
       &lt;value&gt;C:\hadoop-2.8.0\data\namenode&lt;/value&gt;
   &lt;/property&gt;
   &lt;property&gt;
       &lt;name&gt;dfs.datanode.data.dir&lt;/name&gt;
       &lt;value&gt;C:\hadoop-2.8.0\data\datanode&lt;/value&gt;
   &lt;/property&gt;
&lt;/configuration&gt;
</code></pre>
<ol start="5">
<li>Edit file <strong>C:/Hadoop-2.8.0/etc/hadoop/yarn-site.xml</strong>, paste below xml paragraph and save this file.</li>
</ol>
<pre><code>&lt;configuration&gt;
   &lt;property&gt;
    	&lt;name&gt;yarn.nodemanager.aux-services&lt;/name&gt;
    	&lt;value&gt;mapreduce_shuffle&lt;/value&gt;
   &lt;/property&gt;
   &lt;property&gt;
      	&lt;name&gt;yarn.nodemanager.auxservices.mapreduce.shuffle.class&lt;/name&gt;  
	&lt;value&gt;org.apache.hadoop.mapred.ShuffleHandler&lt;/value&gt;
   &lt;/property&gt;
&lt;/configuration&gt;
</code></pre>
<ol start="6">
<li>Edit file <strong>C:/Hadoop-2.8.0/etc/hadoop/hadoop-env.cmd</strong> by closing the command line  <strong>"JAVA_HOME=%JAVA_HOME%"</strong> instead of set  <strong>"JAVA_HOME=C:\Java"</strong> (On C:\java this is path to file jdk.18.0)</li>
</ol>
<p><img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/JavaPathSetup.png" alt="java path"></p>
<h2>Hadoop Configuration</h2>
<ol>
<li>Dowload file Hadoop Configuration.zip (Link: <a href="https://github.com/ShahbazHaroon/Hadoop-On-Windows/blob/master/Hadoop%20Configuration.zip">https://github.com/ShahbazHaroon/Hadoop-On-Windows/blob/master/Hadoop%20Configuration.zip</a>)</li>
<li>Delete file bin on C:\Hadoop-2.8.0\bin, replaced by file bin on file just download (from Hadoop Configuration.zip).</li>
<li>Open cmd and typing command <strong>"hdfs namenode –format"</strong> . You will see
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/HDFSNamenodeFormat.PNG" alt="hdfs namenode –format">
</li>
</ol>
<h2>
<a id="user-content-testing" class="anchor" href="#testing" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-testing" class="anchor" href="#testing"></a>Testing</h2>
<ol>
<li>Open cmd and change directory to "C:\Hadoop-2.8.0\sbin" and type <strong>"start-all.cmd"</strong> to start apache.
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/start-all.PNG" alt="start all">
</li>
<li>Make sure these apps are running</li>
</ol>
<ul>
<li>Hadoop Namenode</li>
<li>Hadoop datanode</li>
<li>YARN Resourc Manager</li>
<li>YARN Node Manager
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/nodes.PNG" alt="hadoop nodes">
</li>
</ul>
<ol start="3">
<li>Open:  <a href="http://localhost:8088" rel="nofollow">http://localhost:8088</a>
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/HadoopCluster.PNG" alt="cluster">
</li>
<li>Open:  <a href="http://localhost:50070" rel="nofollow">http://localhost:50070</a>
<img src="https://github.com/ShahbazHaroon/Hadoop-On-Windows/raw/master/img/HDFS.PNG" alt="hdfs">
</li>
</ol>
<h1>DONE, Hadoop installed.</h1>