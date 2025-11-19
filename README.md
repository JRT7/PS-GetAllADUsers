#populates the variable AllUsers
$AllUsers = Get-ADUser -Filter * -Properties GivenName,Surname,Title,Department,telephoneNumber,mobile,Office,SamAccountName,Enabled | where-object {($_.Enabled -eq $true)} | select-object GivenName,Surname,Title,Department,telephoneNumber,mobile,Office,SamAccountName,Enabled


#Prints out the filled varibel in a grid view
$AllUsers | out-gridview

#Exports to a csv
$AllUsers | Export-csv -path "C:\Jack\AllActiveUsers.csv" -NoTypeInformation
