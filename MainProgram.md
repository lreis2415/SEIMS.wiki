# 1. 读取config.fig文件

在读取config文件时，对TSD_RD和ITP模块进行特殊处理（ModuleFactory::ReadConfigFile函数），把"P", "TMEAN", "TMAX", "TMIN", "SR", "WS", "RM"加到模块名称之后，形成TSD_RD_P等新的模块名，并存储于m_moduleIDs变量。

在解析XML元数据文档的时候（ModuleFactory::ReadInputSetting），同样做了上述处理。

ModuleFactory::Init函数按config文件中的模块列表读取DLL，并提取元数据XML。然后，建立模块之间输入、输出的连接关系。

ModuleFactory::CreateModuleList：从数据库中读取Parameters，并赋值给模块的变量