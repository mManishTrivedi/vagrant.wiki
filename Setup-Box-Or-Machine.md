Box is a **pre-made and portable images** of Operating system. so we can just download it and use it. (Like precise32 available her http://files.vagrantup.com/precise32.box)

Make some folder for vagrant setup 

    $ mkdir -p ~/vagrant/ubuntu/ 
    $ cd  ~/vagrant/ubuntu/
Add Box

    $ vagrant add box BOX-NAME BOX-URL

**BOX-NAME** : Logical box name

**BOX-URL**  : location of the box
like  `$ vagrant box add precise64 http://91.kappa.readybytes.in/intranet/downloads/vagrant/boxes/precise64.box`

Here `precise64` is name of box.

Create an instance

    $ vagrant init precise32
It will be created Project’s Vagrant file i.e. "Vagrantfile" where describe how to configure and provision this machine.
NOTE : In Vagrantfile, **BOX-NAME** will set at `config.vm.box`. 

Its up time 

    $ vagrant up
Now machine will be loaded and boot it. 

Few useful commands:
 
1. Need to get into instance via ssh ` $ vagrant ssh`

2. Halt machine ` $ vagrant halt`

3. Suspend machine ` $ vagrant suspend`

4. Destroy machine ` $ vagrant destroy`

5. Check machine status ` $ vagrant status`
