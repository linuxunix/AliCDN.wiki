Request Method:	GET
Request URL:	http://192.168.1.234:8888/
Django Version:	1.10.4
Exception Type:	TypeError
Exception Value:	
descriptor 'decode' requires a 'str' object but received a 'NoneType'
Exception Location:	/usr/local/AliCDN/cdnapi/Ali_Cdn_Api.py in percent_encode, line 35
Python Executable:	/usr/bin/python
Python Version:	2.7.5


解决方法：
修改/usr/local/AliCDN/cdnapi/Ali_Cdn_Api.py line 35
/usr/local/AliCDN/cdnapi/Ali_Cdn_Api.py更改为  res = urllib.quote(url.decode('UTF-8').encode('utf8'), '')
