
# Pentaho 9.3  Installation in RHEL 9

## 1. Pre-requities 
### 1.1 To update packages

```bash
dnf update

systemctl get-default
```

### 1.2 Supported Java Version
![Image2](Images/Image2.png)

### 1.3 Check JAVA version
```bash
java -version
```

### 1.4 Install JAVA
```bash
sudo dnf install java-11-openjdk -y
java -version
```
### 1.5 If multiple JAVA versions
```bash
sudo alternatives --config java
```
#
##

## 2. Setup
```bash
sudo chown -R pentaho:pentaho pentaho
sudo chmod -R 775 pentaho
```

### 2.1 Login as User Pentaho:
```bash
su - pentaho
```

### 2.2 Move Pentaho File using pentaho user
```bash
chmod +x pentaho-10.xx.............bin

mkdir Pentaho_10

./pentaho-10.......bin
```

### Activation key

```bash
6916-ba8a-ec29-4ca5-a6c4-b458-6ccf-7838
```

### 2.3 Install in Pentaho_10 directory


### 2.4 [Optional] COPY the oracle Jar file in the below server location.
```bash
/home/pentaho/Pentaho_10/server/pentaho-server/tomcat/webapps/pentaho/WEB-INF/lib
/home/pentaho/Pentaho_10/design-tools/data-integration/lib
```


### 2.5 Install Modular and Visualizer

### 2.6 Modular location 
```bash
/home/pentaho/Pentaho_9.3/server/pentaho-server/pentaho-solutions/system
```


### 2.7 Open Ports
```bash
sudo systemctl status firewalld
sudo systemctl start firewalld
sudo systemctl enable firewalld

sudo firewall-cmd --list-all
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```


### Onedrive Link for download:
https://1drv.ms/f/c/cad55001b6d86971/EgfubCf3xfdGk2OJ-qz2fEoBY8HuRhJff5CxbdGZFkbzvg?e=wujhkU    

https://hcpanywhere.hitachivantara.com/u/po2BHZkNkCG0jYEC/dce43303-0d96-4f8d-8b6d-eb834536fccd?lib


### Install python libaries
```bash
python3 --version

sudo dnf install python3-pip -y

pip3 --version

python3 -m venv myenv
source myenv/bin/activate


python3 -m pip install pandas==1.5.3

python3 -m pip install numpy==1.24.2

python3 -m pip install py4j==0.10.9.7

python3 -m pip install matplotlib==3.7.1

python3 -m pip install cx_Oracle


deactivate
```

### Database commands
```bash
cd /var/Pentaho_10/postgresql/bin

./pg_ctl -D /var/Pentaho_10/postgresql/data status

./pg_ctl -D /var/Pentaho_10/postgresql/data start

```


### Database configuration
```bash
cd /var/Pentaho_10/postgresql/data/

vi postgressql.conf

vi pg_hba.conf
```
