from netmiko import *

import telnetlib

import os

import getpass

import sys


file=input("enter file name:")

user=input("enter username:")

password=getpass.getpass()

with open (file) as f:

    for line in f:

        host=line.strip()

        print(host)

        cisco={'device_type':'cisco_ios', 'ip':host, 'username':user, 'password':password}

        net_connect=ConnectHandler(**cisco)

        net_connect.find_prompt()

        output=net_connect.send_command("sh ip int brief")

        print(output)

        x=open("super.txt","w")

        x.write(output)

        x.close()

        

        global End
        

        with open("super.txt") as f:   #writting perticular result

            for line in f:

                if  "Serial5/7" in line:    # defining condition

                    print(HOST+"\t"+line)

                    End=(HOST+"\t"+line)

                    
        w=open("result.txt", "a")
        
        w.write(End)
        
        w.close()
        
        
