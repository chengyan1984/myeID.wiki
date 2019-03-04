**网络身份应用标识编码（appeidcode）**  
“公安部公民网络身份识别系统”向用户签发eID时，会以用户个人身份信息和随机数计算出一个唯一代表用户身份的编码，即用户的网络身份标识编码（eIDcode）。该编码不含任何个人身份信息，且不可逆推出个人身份信息。用户使用eID通过网络向应用方自证身份时，应用方会通过连接“公安部公民网络身份识别系统”的运营和服务机构，请求验证核实用户网络身份的真实性和有效性。一旦用户网络身份通过验证，应用方会得到一个与该应用相对应的用户网络身份应用标识编码（appeIDcode）。因此，虽然用户拥有唯一的网络身份标识编码（eIDcode），但在不同的应用机构只能得到不同的网络身份应用标识编码（appeIDcode），从而避免用户在不同网络应用中的行为数据被汇聚、分析和追踪，最大程度的保护个人身份和隐私信息。  

**应用**  
应用不再存储个人的实名信息，而是存储个人的网络身份应用标识编码（appeidcode）完成相关业务场景。  
不同应用间业务处理时由eID中心完成appeidcodeA → derivedeIDcode → appeidcodeB的转化。  

**实例**  
姓名：董力  
身份证号码：410225199401202323  
derivedeIDcode：AQAAAAFNAjwyutZigMCX670LGk3AC5E5P8dTqfXcRXij7i5EzAjFTr/3LkZRO+V1z1ZU3o8=（长度：72）  

appid：04QT1605171158558412  
appeidcode：Xa8aSqvCxIOWy+zcPGmoS0w+03xHmMpPVJ/pHTzG11wxMDAw（长度：48）  

appid： 03QT1601281547483856  
appeidcode：20PBUllOBWQjVhNNOSrCKoJ7G/JGzFfKuzEGG2AZrIAxMDAw（长度：48）  


