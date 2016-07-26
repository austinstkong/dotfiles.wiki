# Setup passwordless ssh with keys

    local$ ssh-keygen -t dsa
    local$ scp ~/.ssh/id_dsa.pub remote:~/
    local$ ssh username@remote
    remote$ cat ~/id_dsa.pub >> ~/.ssh/authorized_keys
    remote$ chmod 600 ~/.ssh/authorized_keys
    remote$ rm ~/id_dsa.pub
    remote$ exit
    local$ ssh username@remote

## Link dump
 - http://www.tecmint.com/ssh-passwordless-login-with-putty/
 - http://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/
 - http://arbib.it/2008/08/05/shortest-passwordless-ssh-tutorial-ever/