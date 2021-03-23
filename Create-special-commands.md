# Windows Administrator Terminal
## Command Prompt
### Create a new command for `Command Prompt as Admin` terminal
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

![image](https://user-images.githubusercontent.com/95811/109031691-3e40c880-76c5-11eb-8981-2b48fd9570c8.png)
- accept with `OK`

## Powershell Prompt
### Create a new command for `PowerShell as Admin` terminal
- go to menu `Window -> Preferences -> EasyShell -> (2) Command`
- enter `powershell` in the search field
- select `PowerShell` and use `Copy...` button
- in the new dialog 
  - rename to `PowerShell as Admin` or similar
  - Change command to `powershell.exe -command "Start-Process powershell -Verb RunAs -ArgumentList '-NoExit', '-Command', 'cd ${easyshell:container_loc}'"`
![image](https://user-images.githubusercontent.com/95811/109144127-14d57a80-7761-11eb-9946-df2379afaf9a.png)
- accept with `OK`
### Create new menu with the command
- go to menu `Window -> Preferences -> EasyShell -> (1) Menu`
- Use `Add...` button
- enter Filter `powershell`
- select `Open - PowerShell as Admin (User)`

![image](https://user-images.githubusercontent.com/95811/109031898-70eac100-76c5-11eb-8b00-febe2ae5f1a3.png)
- accept with `OK`

### Arrange menu entries
Now you can select the new menu entries and use buttons `Up` and `Down` to move them to the place in the menu you want.

![image](https://user-images.githubusercontent.com/95811/109032353-dc349300-76c5-11eb-8e5f-9d98cad87904.png)

### Test via `Alt + E` or `Alt + O`
Select the resource in you Eclipse explorer and use `Alt + E` or `Alt + O` or context menu to run EasyShell

![image](https://user-images.githubusercontent.com/95811/109032748-40efed80-76c6-11eb-904c-d444ac729d21.png)

# Windows Terminal App
See: https://docs.microsoft.com/de-de/windows/terminal/command-line-arguments?tabs=windows
## Create a new command for `Windows Terminal`
Open EasyShell preferences go to `(2) Command` and add new command:

![image](https://user-images.githubusercontent.com/95811/112133452-047fb680-8bcc-11eb-8d31-a41e0a1ffdb1.png)

* Category `Open`
* Name: `Windows Terminal`
* Command: `wt new-tab -d "${easyshell:container_loc}" --title "${easyshell:project_name}"`

Press `OK `and then `Apply and Close` (because of reloading command issues => will fix this later)

Reopen EasyShell preferences go to `(1) Menu` and create new menu and select new command:

![image](https://user-images.githubusercontent.com/95811/112134165-b919d800-8bcc-11eb-8fa0-4434a5b032e5.png)
Filter: `terminal`
Press `OK ` and then move the new menu entry with `Up` and `Down` to wanted place:

![image](https://user-images.githubusercontent.com/95811/112134334-ecf4fd80-8bcc-11eb-8fe9-37f43c712cce.png)
then `Apply and Close`

Now it should open the folder:

![image](https://user-images.githubusercontent.com/95811/112134839-6d1b6300-8bcd-11eb-836e-22e139805d98.png)

![image](https://user-images.githubusercontent.com/95811/112134954-8f14e580-8bcd-11eb-821e-dcc2c51348bc.png)
