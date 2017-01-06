Welcome to the java-keytool wiki!
第一步：为服务器生成证书

使用keytool为Tomcat生成证书，以“localhost”为例，即keystore文件存放在“D:\server.keystore”，口令为“password” 

keytool -genkey -v -alias Server -keyalg RSA -keystore server.keystore -keysize 1024 -validity 365

控制台全屏复制如下：
D:\>keytool -genkey -v -alias Server -keyalg RSA -keystore server.keystore -keysize 1024 -validity 365
输入密钥库口令:password(实际控制台是不可见的)
再次输入新口令:password(实际控制台是不可见的)
您的名字与姓氏是什么?
  [Unknown]:  localhost
您的组织单位名称是什么?
  [Unknown]:  ss
您的组织名称是什么?
  [Unknown]:  ss
您所在的城市或区域名称是什么?
  [Unknown]:  bj
您所在的省/市/自治区名称是什么?
  [Unknown]:  bj
该单位的双字母国家/地区代码是什么?
  [Unknown]:  cn
CN=localhost, OU=ss, O=ss, L=bj, ST=bj, C=cn是否正确?
  [否]:  y


正在为以下对象生成 2,048 位RSA密钥对和自签名证书 (SHA256withRSA) (有效期为 90 天):
         CN=localhost, OU=ss, O=ss, L=bj, ST=bj, C=cn
输入 <Server> 的密钥口令
        (如果和密钥库口令相同, 按回车):(直接回车)
[正在存储server.keystore]


第二步：为客户端生成证书

下一步是为浏览器生成证书，以便让服务器来验证它。为了能将证书顺利导入至IE和Firefox，证书格式应该是PKCS12，因此，使用如下命令生成：
keytool -genkey -keystore cert.p12 -alias iekey -storepass PASSWORD -keyalg RSA -storetype PKCS12 -keysize 1024 -validity 365

控制台全屏复制如下：
D:\>keytool -genkey -keystore cert.p12 -alias iekey -storepass PASSWORD -keyalg RSA -storetype PKCS12
您的名字与姓氏是什么?
  [Unknown]:  myCert
您的组织单位名称是什么?
  [Unknown]:  ryan
您的组织名称是什么?
  [Unknown]:  ryan
您所在的城市或区域名称是什么?
  [Unknown]:  cq
您所在的省/市/自治区名称是什么?
  [Unknown]:  cq
该单位的双字母国家/地区代码是什么?
  [Unknown]:  cn
CN=myCert, OU=ryan, O=ryan, L=cq, ST=cq, C=cn是否正确?
  [否]:  y
 
对应的证书库存放在“D:/cert.p12”，客户端的CN可以是任意值。稍候，我们将把这个“my.p12”证书库导入到IE和Firefox中。


第三步：让服务器信任客户端证书

由于是双向SSL认证，服务器必须要信任客户端证书，因此，必须把客户端证书添加为服务器的信任认证。由于不能直接将PKCS12格式的证书库导入，我们必须先把客户端证书导出为一个单独的CER文件，使用如下命令：

keytool -export -file cert.cer -keystore cert.p12 -alias iekey -storepass PASSWORD  -storetype PKCS12 -rfc

通过以上命令，客户端证书就被我们导出到“D:/cert.cer”文件了。下一步，是将该文件导入到服务器的证书库，添加为一个信任证书：

keytool -import -v -file cert.cer -keystore server.keystore

通过list命令查看服务器的证书库，我们可以看到两个输入，一个是服务器证书，一个是受信任的客户端证书：

keytool -list -keystore server.keystore

第四步：配置Tomcat服务器

打开Tomcat根目录下的/conf/server.xml，找到如下配置段，修改如下：

<Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true"
    maxThreads="150" scheme="https" secure="true"
    clientAuth="true" sslProtocol="TLS"
    keystoreFile="D:/Tomcat 6.0/SSLkey/server.keystore" keystorePass="PASSWORD"
    truststoreFile="D:/Tomcat 6.0/SSLkey/server.keystore" truststorePass="PASSWORD"
/>

第五步：导入客户端证书

如果设置了clientAuth="true"，则需要强制验证客户端证书。双击“C:/iecert.p12”即可将证书导入至IE：
p12 证书直接双击然后按提示下一步就可导入。

配置中我遇到的问题：
按常规配置方式 在 server.xml里添加如下 配置 ：
<Connector port="443" protocol="HTTP/1.1" SSLEnabled="true"
                maxThreads="150" scheme="https" secure="true"
                keystoreFile="conf/cnzz.freeca.cn.jks" keystorePass="123"
                clientAuth="false" sslProtocol="TLS" /> 
分析：
 
方法：
在 Tomcat 中注释掉 下面的配置：
<Listener className="org.apache.catalina.core.AprLifecycleListener" SSLEngine="on" /> 

重新启动 Tomcat ，443已经能正常启动，再看下日志：
2011-12-29 10:30:14 org.apache.coyote.AbstractProtocol init
信息: Initializing ProtocolHandler ["http-bio-80"]
2011-12-29 10:30:14 org.apache.coyote.AbstractProtocol init
信息: Initializing ProtocolHandler ["ajp-bio-8009"]
2011-12-29 10:30:14 org.apache.coyote.AbstractProtocol init
信息: Initializing ProtocolHandler ["http-bio-443"]
2011-12-29 10:30:14 org.apache.catalina.startup.Catalina load
信息: Initialization processed in 1300 ms
2011-12-29 10:30:14 org.apache.catalina.core.StandardService startInternal
信息: Starting service Catalina
2011-12-29 10:30:14 org.apache.catalina.core.StandardEngine startInternal
信息: Starting Servlet Engine: Apache Tomcat/7.0.16
