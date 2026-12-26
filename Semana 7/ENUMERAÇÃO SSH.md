![[Pasted image 20260625123821.png]]

utilize o ssh -v 172.15.2.2 para conseguir ver os metodos de autheticação aceitas

se o servidor nao aceitar use ssh \
-o HostKeyAlgorithms=+ssh-rsa \
-o PubkeyAcceptedAlgorithms=+ssh-rsa \
camila@172.16.1.31