## Welcome to use The CTWLogger class in your source code.  
the file **TWLogger.h** and **TWLogger.cpp** is the core implement of logger.  
you can just Add above two files and **TWSmartPointer.h** to your project, and then you can use it to logger something you want to log.  

###Usage:  
####The common log interface:
- WRITE_INFO_LOG/PARAM
- WRITE_DEBUG_LOG/PARAM
- WRITE_WARN_LOG/PARAM
- WRITE_ERROR_LOG/PARAM
WRITE_*_LOG only convey a string to record while WRITE_*_PARAM can convey params just like **printf**
INFOR/DEBUG/WARN/ERROR indicates the error level which represents prefix mark in every record item in log file.
####The record file:
- the log record will store in a folder named "LogFiles" at locate place  where your executive program locates default useless you invoke **SetFileWriteMode** function before invoke WRITE* interfaces.
- Every log file would store in locate disk formatted as 'YYYY-MM-dd.log'


the macro definition *TWINKLE_LOGGER_VERSION* in **TWLogger.h** defines two usaged format for the logger.

