Welcome to the vagrant-hadoop-cluster wiki!

This Wiki will contain the notes I have made while building this cluster, such as the links I have used and any notes on version compatibility.

# Sedona compatibility

| OS | JVM | Hadoop | MySQL | PySpark | Sedona JAR files | PySpark Sedona Config | Result |
|----|-----|--------|-------|---------|------------------|-|-|
| Ubuntu 20.04 (focal64) | OpenJDK 11.0.1 | 3.3.6 | Latest (apt-get) | 1.4.1 Hadoop3 | geotools-wrapper-1.5.0-28.2.jar |  org.apache.sedona:sedona-python-adapter-3.0_2.12:1.1.0-incubating,org.datasyslab:geotools-wrapper:1.5.0-28.2' | Working but not giving proper SQL errors


# Software Compatibility
| OS | Java | Hadoop | Zookeeper | Spark | Hive | MySQL | Sedona | Result
|-------------------------|-----------|-|-|-|-|-|-|-|
| Ubuntu 14.04 (trusty64) | OpenJDK 8 |-|-|-|-|-|-|Works|
| Ubuntu 16.04 (xenial64) | OpenJDK 8 |-|-|-|-|-|-|Works|
| Ubuntu 18.04 (bionic64) | OpenJDK 8 |-|-|-|-|-|-|Untested|
| Ubuntu 20.04 (focal64)  | OpenJDK 8 |-|-|-|-|-|-|Untested|
| Ubuntu 22.04 (jammy64) | OpenJDK 8 |-|-|-|-|-|-|Untested|

# Useful Links

These pages will contain information relevant to setting up and running a Hadoop cluster
- Ubuntu versions: https://wiki.ubuntu.com/Releases
- Ubuntu Vagrant boxes: https://app.vagrantup.com/ubuntu