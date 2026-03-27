working on what works best for me when it comes to academic as well as procrastanation it helps to work with joe meeting to help me make my self do the work i say i want to do i also enjoy documentation and keeping my shit organzied helps me dial in 

## Readings 
--PowerShell for system administrators 
* most commands have parameters which are values you give(or pass) to a command to customize its behavior  
      exmp. get-command has lots of diffrent parameters which can return specific commands
* using verb parameter on get-command you can limit that huge command to only thoes that use the get verb 
      exmp. "Get-Command -Verb Get
    
* you can limit the search even more by using the noun parameter to specify the content noun as seen by the exammple 
      exmp. "Get-Command -Verb Get -Noun Content"

* if results are still to narrow you can just use only noun paramter
      exmp "Get-Command  -Noun Content"

* there is also the Name Paramter that you can use which will show entire command name 
      exmp "Get-Command -Name Get-Content"

