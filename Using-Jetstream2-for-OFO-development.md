# Getting set up

### New users

These steps are required once per new user.

1. Create an [ACCESS](https://access-ci.org/) account and provide your username to Derek, Mike, or Tyson so they can add you to our project.
1. Create (or locate an existing) SSH key.
1. Add your public SSH key in [Exosphere](https://jetstream2.exosphere.app/): Log in with your ACCESS credentials (once added to our project), go to our project/allocation, click Create in the top right, and click SSH Public Key. Enter a public key name (e.g. `derek-laptop01`) and the key text.

### New VMs

These steps are required once for each new VM that a user desires. This should be done during initial onboarding (after the new user steps above), and it can also be done whenever an updated VM is desired. There are two main types of updates that may trigger users to want a new VM:

- Jetstream2 updates their featured Ubuntu image
- OFO updates its [development VM template](https://github.com/open-forest-observatory/cacao-terraform-ofo) (which is applied on top of the current Jetstream2 featured Ubuntu image)

VM creation is currently a partially manual process, until CyVerse's CACAO is able to support custom templates (in active development). Currently, to obtain a new VM:

1. Ask Jeremy (optionally via Derek) to create one for you, with a name in the sequence `ofodev-<firstname>-01`. Provide the text of your public SSH key, which you'll use to log in to the VM. They will provide you with the VM's IP address. Wait for the machine to build (may take about 30 min).
1. SSH into the machine: `ssh ubuntu@<ip address>`
  1. If you lose track of the IP address, you can find it in [Exosphere](https://jetstream2.exosphere.app/): go to our project/allocation, click on Instances, clear the filter for instance creation user, and find your VM by name.
1. Remove all SSH keys except yours: `nano ~/.ssh/authorized_keys` and delete all lines except the one with your public key
1. Set a password for the `ubuntu` user: `sudo passwd ubuntu`

Now you should be the only one who can access this instance/VM, so it should be safe to store credentials on. Examples of credentials you might store are: a Box account login (stored in `rclone`), so you can transfer files between the VM and Box; GitHub credentials, so you can push to repos without entering a password every time.

**RStudio Server setup:** RStudio Server is installed and can be accessed at `<ip address>:8787`. However, this form of access *should not be used* because it does not use a SSL connection and it involves sending user credentials (which could be intercepted). Configure your VM to use SSL for RStudio Server by following the instructions [here](https://stackoverflow.com/questions/53102584/how-can-i-set-up-an-rstudio-server-to-run-with-ssl-on-aws). Once configured, you can access RStudio Server over SSL at `https://<ip address>`. We are working to build this setup into the OFO dev image template. 

#### GUI remote desktop access to VMs

GUI (remote desktop) access is useful for tasks such as viewing geospatial data layers in QGIS, viewing drone images, and (sometimes) organizing files and folders. Until CyVerse CACAO is working with custom templates, the instances created using the above steps will not work with Guacamole, the nice platform for remote desktop access that is built into Exosphere. Therefore, we need to create a clone of your instance within Exosphere:
1. In Exosphere, open our project/allocation, click on Instances, remove the user filter, and find your instance. Open it, and in the Actions menu in the top right, choose "Image". Type the name `<instance name>_image-01` (or a sequential increment).
1. Next, in the Create menu in the top right, choose Instance. Select the 'By Image' tab. Find the image you just created and click Create Instance.
1. For the Name, enter `<original VM name>_exo`. Choose the size (recommend starting with m3.small and upsizing later if necessary). The root disk size selected is irrelevant (it will use what the source image used). Enable web desktop. Choose your SSH public key. Click Create. Wait for the instance to build.

This new Exosphere-generated instance will be the same as your original instance except (1) it will have more features (especially Web Desktop) accessible via Exosphere, (2) it will have an additional user called `exouser`, and (3) it can be logged into using `exouser` without an SSH key. The password for this user is given on the instance's page in Exosphere. Because of this additional user, anyone in our project can log into this instance, so **it is not safe to store your credentials on** (unless you fully trust everyone in our project). You can also log into it via SSH with the same `ssh ubuntu@<ip address>` form as your original instance, but with the new VM's IP address (which you can find on Exosphere).

# Basic instance access and management

### SSH access

SSH into your instance using `ssh ubuntu@<ip address>`. You can find the IP address of your instance in Exosphere, under our project/allocation, under Instances. You may need to remove the user filter that is on by default.

### Remote desktop access

To access a graphical remote desktop in a browser tab (currently only applicable to instances created via Exosphere), navigate to that instance's page in [Exosphere](https://jetstream2.exosphere.app/) and click the  "Web Desktop" button.

### Shelving and unshelving

It is **very important** that you shelve your instances when not using them, especially the larger instances. Do this via the instance's page in [Exosphere](https://jetstream2.exosphere.app/), under the Actions menu in the top right. Note that this has the same effect as powering off a computer; i.e. all unsaved work will be lost and next time you will start from a fresh boot. Unshelve your instance in the same way, but selecting Unshelve in the Actions menu.

### Resizing

Resize an instance via the Actions menu on the top right of the instance page in [Exosphere](https://jetstream2.exosphere.app/). This is super useful to enable you do do simple tasks like coding and low-compute testing with a small instance (uses less of our allocation budget) and then sizing up when necessary for large compute jobs. Note that resizing involves a reboot, so any unsaved work will be lost.

### More details

More details on instance access and management can be found in the [Jetstream2 documentation](https://docs.jetstream-cloud.org/), including:
- [Accessing an Exosphere Instance](https://docs.jetstream-cloud.org/ui/exo/access-instance/)
- [Instance Management Actions](https://docs.jetstream-cloud.org/ui/exo/manage/#instance-management-actions)
 
## Jupyter notebook

You can get a Jupyter notebook in a browser tab (accessible from anywhere on the internet) using Jupyter server on any Jetstream2 instance. It's best if you start the server from the root of the ofo-share folder so you have easy access to all files there. Run:

```
cd /ofo-share/
/ofo-share/utils/environments/jetstream/jupyter-notebook.sh
```

then copy the last URL shown in the terminal and paste it into a browser. Inside the notebook you should be able to choose different "kernels" (conda environments) that are configured for the user account running the server. It defaults to the environment that was activated at the time the notebook was started. When you're done, shut down the notebook server (either from the notebook or the terminal) to prevent access to the server by others.
