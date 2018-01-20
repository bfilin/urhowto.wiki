## install urweb in freebsd jail (release 20170720)

**1) install mlton and then point gcc:**  
 pkg install mlton    
 ln -s /usr/local/bin/gcc6 /usr/local/bin/gcc  

**2) Download**  
git clone https://github.com/urweb/urweb  
fetch http://www.impredicative.com/ur/urweb-20170720.tgz  
tar zxvf urweb-20170720.tgz  

**3) Fixup release:**  
a)using tests from git:    
cd urweb-20170720   
cp -r ../urweb/tests .     

b) fix loopback for ipv6 test (lo0), edit Makefile:    
if (ifconfig lo0 | grep -q inet6);   

**3) Compile, test and install**  
./configure  
gmake  
gmake tests  
gmake install  


***

**Install ajaxUpload, email and other libs**   
git clone URL   
cd DIR   
autoreconf -i  
./configure   
gmake  
gmake install  

