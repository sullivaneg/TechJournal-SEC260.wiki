# Add User   
1. Add User   
   
    '''
    useradd emma
    '''   
   
2. Change User password   
   
    '''
    passwd emma
    '''   
   
# Add User to root group   
1. For Rocky Linux: Add user to Wheel Group   
   
    '''
    usermod -aG wheel emma
    '''   
   
2. For Ubuntu: Add user to sudo group   
   
    '''
    usermod -aG sudo emma
    '''   
   

***

   

