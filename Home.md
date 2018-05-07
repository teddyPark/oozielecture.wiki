# 환경 셋팅하기

## 1. set ambari password
ssh -p 2222 root@localhost (root / hadoop)
sudo ambari-admin-password-reset
https://ko.hortonworks.com/tutorial/learning-the-ropes-of-the-hortonworks-sandbox/#admin-password-reset

## 2. set oozie timezone
oozie > configs > custom oozie-site
Add property.. > oozie.processing.timezone=GMT+0900

## 3. 실습 데이터 HDFS 복사
unzip stage-data.zip
hadoop fs -put stage-data /.
sudo -u hdfs hadoop fs -chown -R hive /stage-data/ml-100k
hadoop fs -ls -R /stage-data

## 4. oozie web ui framework 복사
cd ~
cp ext-2.2.zip /usr/hdp/current/oozie-server/libext/.

cd /usr/hdp/current/oozie-server/
bin/oozie-setup.sh prepare-war