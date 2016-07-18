# How to login

Jenkins runs in a VM.

    $ ssh ozizka@wonka.mw.lab.eng.bos.redhat.com
    $ ssh cloud-user@192.168.122.52

After that, you can become a root by `sudo su`.

Before that, you have to generate your RSA key and send it to the VM owner.

    ssh-keygen -t rsa -C "ozizka@redhat.com"
    cat ~/.ssh/id_rsa.pub
