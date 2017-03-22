# Information

Due to an inefficient driver OpenGL will perform poorly on AMD GPUs. The driver lacks performance optimizations as well as several working extensions that are currently bugged.  

The issues have been reported on the AMD support forum for a year now, but any fixes AMD has released so far have either introduced new bugs or reintroduced old bugs.

There is a PCSX2 git discussion topic regarding the mentioned issues [here.](https://github.com/PCSX2/pcsx2/issues/1552)
***
### List of issues:
* **SSO (Separate Shader Objects Extension) is broken on AMD drivers**.It causes garbled graphics every time the extension is enabled. A workaround has been added on PCSX2 regarding the issue. Link to issue on AMD support forum is [here.](https://community.amd.com/thread/194895)

* **Dual Source Blending is broken on AMD drivers.** This bug was introduced in mid 2016 AMD OpenGL Drivers. It causes BSODs and crashes the display driver on Windows. A workaround is to keep Blending Unit Accuracy set to at least the default "Basic" level. Link to issue on AMD support forum is [here.](https://community.amd.com/thread/205702)

* **OpenGL runs 10-60% slower compared to Direc3D.** This is an optimization issue on AMD's side. There is no workaround for this issue. People will need to wait for a proper working driver. Link to issue on AMD support forum is [here.](https://community.amd.com/thread/206176)
***
### QA:
**Q: Can I still run OpenGL with all the present issues?**  
A: Yes , expect slower performance and use any workarounds present.

**Q: My PC keeps crashing , what can I do ?**  
A: Make sure to keep Blending Unit Accuracy set to at least the default "Basic" level.

**Q: The graphics look buggy / garbage display ?**  
A: Make sure to keep Blending Unit Accuracy set to at least the default "Basic" level.

**Q: Any ways to improve performance on OpenGL ?**  
A: Use the default GSdx plugin settings.