# Test Methodology and Test Process

คณะผู้จัดทำได้ทำวิธีการตรวจสอบคือ ทดสอบแบบอัตโนมัติ (Automated test) และทดสอบแบบทดสอบด้วยมือ (Manual test) 
* การทดสอบแบบอัตโนมัติ เป็นการเขียนสคริปต์สำหรับใช้ในการทดสอบระดับ UAT (User Acceptance Test) ด้วย Robot Framework

  โดยการติดตั้ง Robot Framework ประกอบด้วย 

-Install Python 3.4+ [:arrow_double_down:](https://www.python.org/downloads/) 

-Install PIP (Python installer package) [:arrow_double_down:](https://pip.pypa.io/en/latest/installing.html)


-Install Robot Framework through PIP [:arrow_double_down:](https://github.com/robotframework/robotframework/blob/master/INSTALL.rst)


-Install Selenium Library for Robot Framework [:arrow_double_down:](https://github.com/robotframework/SeleniumLibrary)


-Install Webdrivermanager and web drivers that you need


***
สภาพแวดล้อมในการทดสอบ (Testing Environment)

1. ฮาร์ดแวร์(Hardware)

Acer

ชื่อหน่วยประมวลผล: Intel core i5

ความเร็วหน่วยประมวลผล: 2.5 GHz

หน่วยความจำ: 4 GB

2. ซอฟต์แวร์(software)

ระบบปฏิบัติ: Windows 10 Pro

การบราวเซอร์: Google chrome เวอร์ชั่น 80.0.3987.106