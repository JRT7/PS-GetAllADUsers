#populates the variable AllUsers
$AllUsers = Get-ADUser -Filter * -Properties GivenName,Surname,Title,Department,telephoneNumber,mobile,Office,SamAccountName,Enabled 


#Prints out the filled varibel in a grid view
$AllUsers | out-gridview
