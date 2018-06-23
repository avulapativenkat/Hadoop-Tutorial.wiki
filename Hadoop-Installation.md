Welcome to the Hadoop-Tutorial wiki!

**Introduction**
* We can install hadoop in three modes, those are
    * Local (all componenets run on single node and everything is a single service).
    * Psuedo-Distributed (all components run on single node and each component runs as a seperate 
      service/deamon).
    * Fully Distributed (components run on multiple nodes and prefured for production cluster)

**Prerequisites**
* Install any Linux (Ubuntu) os on the system.
* Install java7 (JDK1.7) and later versions.
* Configure passwordless SSH.
* Install VIM(optional)

**Configuring Passwordless SSH**
* Run the following commands
   * sudo apt install ssh.
   * sudo apt install sshd
   * ssh-keygen -t rsa and don't give any values (press enter button).
* Go to **.ssh** folder (cd ~/.ssh)
* Run **cp id_rsa.pub authorized_keys**(copy public keys into authorized_keys).
* Check weather passwordless SHH configured properly or not (run **ssh hostname**, it should ask any password).
**Hadoop Installation**
* Here these below configurations are for psuedo distibuted mode.
* Download hadoop from this link  http://hadoop.apache.org/releases.html.
* Extract tar file and move the extracted hadoop folder into working directory (ex: bigdata).
* Add environment variable into .bashrc(export HADOOP_PREFIX) and bin to $PATH. 
* Go to hadoop configuration folder (path to hadoop/etc/hadoop).
* Configure java in hadoop-env.sh,mapred-env.sh and yarn-env.sh (ex: export JAVA_HOME=$JAVA_HOME)
* Configure **core-site.xml** (here we'll configure cluster core(hdfs root) level configuretionsand all default core configurations is there in core-default.xml.
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->

<configuration>
  <property>
   <name>fs.default.name</name>
   <value>hdfs://ubuntu:9000</value>
  </property>
</configuration>
```
* Configure **hdfs-site.xml** (here we'll configure replication factor, namenode metadata storage path, datanode storage path)
```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->

<configuration>

 <property>
  <name>dfs.replication</name>
  <value>1</value>
 </property>
 
 <property>
  <name>dfs.namenode.name.dir</name>
  <value>/home/venkat/bigdata/hdfsdata/name</value>
 </property>
 
 <property>
  <name>dfs.datanode.data.dir</name>
  <value>/home/venkat/bigdata/hdfsdata/data</value>
 </property>
</configuration>
```
* Configuring **mapred-site.xml** (here we'll configure mapreduce configurations like framework, compression and etc..)
```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->

<configuration>
  
 <property>
  <name>mapreduce.framework.name</name>
  <value>yarn</value>
 </property>

</configuration>
```

* Confuguring **yarn-site.xml** (here we'll configure all yarn confugurations like scheduler confuguration).
```
<?xml version="1.0"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->
<configuration>

<!-- Site specific YARN configuration properties -->

   <property>
      <name>yarn.nodemanager.aux-services</name>
      <value>mapreduce_shuffle</value>
    </property>


</configuration>
```
* Confuguring **slaves** (here we'll put all datanode hostnames)
```
host1
host2
.
.
..
hostn
```
* Format namenode by using this command.
    * hadoop namenode -format
* start hadoop cluster by using **start-all.sh**
* Run **jps** command to see all running java processes and see weather hadoop is installed properly or not.
```
18628 DataNode
18440 NameNode
19176 NodeManager
18858 SecondaryNameNode
19033 ResourceManager
11195 Jps
```
