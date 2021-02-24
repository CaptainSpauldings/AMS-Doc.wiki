## DESCRIPTION

This core function initializes all the `core.kernel` structures and creates the kernel tasks with ID #1.  
It also initializes all the FlyWithLua's callbacks used by the kernel's functions.

This function is invoked automatically when AMS is loaded for the first time.

## IMPLEMENTATION DIAGRAM
![core_process - Schematics](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Images/ams.core.kernel/init_core_process%20(Schema).png)

## FLOWCHART
![init_core_process - Flow](https://github.com/CaptainSpauldings/AMS-Doc/raw/main/Images/ams.core.kernel/init_core_process.png)