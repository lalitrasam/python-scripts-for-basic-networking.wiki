import telnetlib #telnet enabling library

import os #ping enabling library

import sys

import getpass

import platform #ping enabling library

file=input("enter file name:")

user=input("enter username:")

password=getpass.getpass()

with open(file) as f:

    for line in f:

        HOST=line.strip() #will strip each line in txt file

        print(HOST)

        result=0 #initiating variable

        response= os.system("ping\t"+ HOST) #ping statement syntax

        if response==0:

            result=str(HOST+"\t is up")

            print(HOST+"\t is up")

        else:

            print(HOST+"\t is down")

        z=open("IPping.txt","a") # syntax for writing each result on next line

        z.write(result+"\n") #writting result in txt file

        z.close()

        tn=telnetlib.Telnet(HOST) #telnet syntax

        tn.read_until(b"Username:") # will read until username appear

        tn.write(user.encode('ascii')+b"\n") #username string writting syntax

        if True:

            tn.read_until(b"Password:")

            tn.write(password.encode('ascii')+b"\n") #password string writting syntax

        tn.write(b"en\n")
        
        tn.write(b"cisco\n")
        
        tn.write(b"show int des\n") #any command you like to execute

        tn.write(b" exit\n")

        new=tn.read_all().decode('ascii') #read all output of command

        y=new
        

        print(y)

        x=open("super.txt","w") # syntax for over writing each result 

        x.write(y) #writting result in txt file

        x.close()
        
        End=0
        
        with open("super.txt") as f:   #writting perticular result
            for line in f:
                if  "Se5/7" in line:    # defining condition
                    print(HOST+"\t"+line)
                    End=(HOST+"\t"+line)
                    
        w=open("result.txt", "a")
        
        w.write(End)
        
        w.close()
        
        z.close()