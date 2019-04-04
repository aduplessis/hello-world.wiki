# Welcome to the hello-world wiki!

***

```vba
''' Focus by Anton Du Plessis, copyright © 2019, all rights reserved.
Option Private Module
Option Explicit

''' *************************************************************************
''' Global Constant Declarations Follow
''' *************************************************************************
''' Application identification constants.
Public Const gszCOMPANY As String = "Russell Templar"
Public Const gszAPPFILENAME As String = "Focus.xlam"

Public Const gszURL As String = "http://www.russelltemplar.com"
Public Const gszAPP_TITLE As String = "Focus"             ''' Title of the application.
Public Const gszVERSION As String = "3.9"                 ''' Application version number.
Public Const gszBUILD As String = ".01"
Public Const gszVERSIONMonth As String = "March 2019"
Public Const gszCOPYRIGHT As String = "Copyright © 2019 Russell Templar"

'Ad Hoc
Public gaJournalArchiveFolder As String 'Journal Archive Location
Public gaJournalSaveFolder As String 'Journal Save Location
Public gaAPBackupFolder As String 'AP Backup Location

'License
Public Const IsLicenseRequired As Boolean = True
Public Const FreeDays As Integer = 15
Public Const DaysBetweenChecks As Integer = 120
Public Const LogEvents As Boolean = True
Public LicenseAgreed As Boolean
Public UserAgreed As String
Public DateAgreed As Date
Public DateFirstUsed As Date
```