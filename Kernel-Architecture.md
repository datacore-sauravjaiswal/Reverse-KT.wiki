# Kernel Architecture

## User Mode

These are user application which are created by the us the application programmer. They represent the user task.


### System Process

The System Process are the executable files running in the user mode but they are providing the services to the kernel. They sort of compliments the kernel by doing the task which the kernel does not do.


- Session Manager
- WinLogon

  So, when we boot up into the windows, We login in by providing the Username and the password to the UI. The UI is the part of the winLogon process. The winLogon only accept the details. It does not authenticates.  Rather pass the details by encrypting the details to LSASS
  

- LSASS

  Local Security SubSystem
  

- Service Control Manager

### Services

- Services.Exe
- WInMgt.exe
- SpoolSv.exe

### Applications

- Task Manager
- Explorer
- User Application
- SubSystem DLL's

### Environment SubSystem

- POSIX
- OS/2
- Windows

## NTDLL.DLL

## Kernel Mode

### System Service Dispatcher

### Kernel Mode Callable Interface

- I/O Manager

	- Device FIle Sys Drivers

- File System cache
- Object Manger
- Power Mgr
- Security Reference Monitor
- Virtual Memory
- Processes and Threads
- Configuration Manager
- Local Procedure call

### Windows User GDI

### Graphics Drivers

### Kernel

### Hardware Abstraction Layer
