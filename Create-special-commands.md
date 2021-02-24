# Windows Administrator Terminal
## Command Prompt
### Create a new command for cmd admin terminal: `powershell.exe "Start-Process cmd -Verb RunAs"`
- go to menu `Window -> Preferences -> EasyShell -> (2) Command`
- enter `prompt` in the search field
- select `Command Prompt` and use `Copy...` button
- in the new dialog 
  - rename to `Command Prompt as Admin` or similar
  - select `Working directory` checkbox
  - Change command to `powershell.exe "Start-Process cmd -Verb RunAs"`
![image](https://user-images.githubusercontent.com/95811/109027578-3d0d9c80-76c1-11eb-9315-ce016be96667.png)
- accept with `OK`
### Create new menu with the command
- go to menu `Window -> Preferences -> EasyShell -> (1) Menu`
- Use `Add...` button
- enter Filter `admin`
- select `Open - Command Prompt as Admin (User)`
![image](https://user-images.githubusercontent.com/95811/109029446-236d5480-76c3-11eb-946a-0375f9b35bd5.png)
- accept with `OK`

## Powershell Prompt
### Create a new command for powershell admin terminal: `powershell.exe "Start-Process powershell -Verb RunAs"`
- go to menu `Window -> Preferences -> EasyShell -> (2) Command`
- enter `powershell` in the search field
- select `PowerShell` and use `Copy...` button
- in the new dialog 
  - rename to `PowerShell as Admin` or similar
  - select `Working directory` checkbox
  - Change command to `powershell.exe "Start-Process powershell -Verb RunAs"`
![image](https://user-images.githubusercontent.com/95811/109028006-aab9c880-76c1-11eb-9c8b-654a03bc045a.png)
- accept with `OK`
### Create new menu with the command
- go to menu `Window -> Preferences -> EasyShell -> (1) Menu`
- Use `Add...` button
- enter Filter `admin`
- select `Open - PowerShell as Admin (User)`
![image](https://user-images.githubusercontent.com/95811/109029446-236d5480-76c3-11eb-946a-0375f9b35bd5.png)
- accept with `OK`