在安装mongoDB过程遇到的问题：  
出现处理器类型不支持问题，说明mongoDB不符合系统的版本位数，需要下载相应的版本。  
在创建数据库过程中：  
STORAGE  [initandlisten] exception in initAndList
en: 28663 Cannot start server. The default storage engine 'wiredTiger' is not av
ailable with this build of mongod. Please specify a different storage engine exp
licitly, e.g. --storageEngine=mmapv1., terminating  
原因是安装mongodb时，默认的storageEngine设置不支持Windows 32bit版本，需要切换。  
mongod --storageEngine=mmapv1 --dbpath [your-path]  
参考：http://blog.csdn.net/hotdust/article/details/51348731  
mongoDB启不来参考：http://www.2cto.com/database/201307/227526.html
