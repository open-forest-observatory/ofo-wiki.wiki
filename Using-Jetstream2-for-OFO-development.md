# Getting set up

### New users

These steps are required once per new user.

1. Create an [ACCESS](https://access-ci.org/) account and provide your username to Derek, Jeff, or Tyson, so they can add you to our project.
1. Create (or locate an existing) SSH key. Here's [a detailed tutorial](https://happygitwithr.com/ssh-keys) with some good context (you can skip the R-specific parts).
1. [Once added to our ACCESS project:] Add your public SSH key in [CACAO](https://cacao.jetstream-cloud.org/): Log in with your ACCESS credentials, go to Credentials, click Add Credential in the top right, and click SSH Public Key. Enter a public key name (e.g. `derek-laptop01`) and paste in the key text.
1. Add your public SSH key in [Exosphere](https://jetstream2.exosphere.app/): Log in with your ACCESS credentials (once added to our project), go to our project/allocation (BIO220124), click Create in the top right, and click SSH Public Key. Enter a public key name (e.g. derek-laptop01) and paste in the key text.

### New VMs

These steps are required once for each new VM that a user desires. This should be done during initial onboarding (after the new user steps above), and it can also be done whenever an updated VM is desired. There are several events that may trigger users to want a new VM:

- Jetstream2 updates their featured Ubuntu image
- OFO updates its [development VM template](https://github.com/open-forest-observatory/cacao-terraform-ofo) (which is applied on top of the current Jetstream2 featured Ubuntu image)
- You need more compute nodes
- You screwed up your VM configuration and want to start fresh

The steps to create a new instance(s) are:

1. Go to [CACAO](https://cacao.jetstream-cloud.org) and select the Deployments tab on the left. Click Add Deployment, select the OFO dev template from the list, and click Next. For Instance Name, enter a name that's descriptive to you and starts with your name. For example, `derek-dev` or simply `derek`.
1. SSH into the machine: `ssh ubuntu@<ip address>`
  1. If you lose track of the IP address, you can find it in [Exosphere](https://jetstream2.exosphere.app/): go to our project/allocation, click on Instances, clear the filter for instance creation user, and find your VM by name.
1. Remove all SSH keys except yours: `nano ~/.ssh/authorized_keys` and delete all lines except the one with your public key. Note that if you lose your private key, you will not be able to log in.
1. Set a password for the `ubuntu` user: `sudo passwd ubuntu`

Now you should be the only one who can access this instance/VM, so it should be safe to store credentials on. Examples of credentials you might store are: a Box account login (stored in `rclone`; see below), so you can transfer files between the VM and Box; GitHub credentials, so you can push to repos without entering a password every time.

**RStudio Server setup:** RStudio Server is installed and can be accessed at `<ip address>:8787`. However, this form of access *should not be used* because it does not use a SSL connection and it involves sending user credentials (which could be intercepted). Configure your VM to use SSL for RStudio Server by following the instructions [here](https://stackoverflow.com/questions/53102584/how-can-i-set-up-an-rstudio-server-to-run-with-ssl-on-aws). Once configured, you can access RStudio Server over SSL at `https://<ip address>`. We are working to build this setup into the OFO dev image template. The first time you access RStudio Server via HTTPS, you will likely get a warning about an unsigned SSL certificate, but that is OK; it's the certificate installed by OFO staff and it enables a secure connection even though it's not signed.

#### GUI remote desktop access to VMs

GUI (remote desktop) access is useful for tasks such as viewing geospatial data layers in QGIS, viewing drone images, and (sometimes) organizing files and folders. Until CyVerse CACAO is working with custom templates, the instances created using the above steps will not work with Guacamole, the nice platform for remote desktop access that is built into Exosphere. Therefore, we need to create a clone of your instance within Exosphere:
1. In Exosphere, open our project/allocation, click on Instances, remove the user filter, and find your instance. Open it, and in the Actions menu in the top right, choose "Image". Type the name `<instance name>_image-01` (or a sequential increment).
1. Next, in the Create menu in the top right, choose Instance. Select the 'By Image' tab. Find the image you just created and click Create Instance.
1. For the Name, enter `<original VM name>_exo`. Choose the size (recommend starting with m3.small and upsizing later if necessary). The root disk size selected is irrelevant (it will use what the source image used). Enable web desktop. Choose your SSH public key. Click Create. Wait for the instance to build.
1. Connect to the instance via SSH: `ssh ubuntu@<ip address>` (get the instance's IP address from its Exosphere page) and add the `exouser` user to the `ubuntu` group: `sudo usermod -a -G ubuntu exouser`.

This new Exosphere-generated instance will be the same as your original instance except (1) it will have more features (especially Web Desktop) accessible via Exosphere, (2) it will have an additional user called `exouser`, and (3) it can be logged into using `exouser` without an SSH key. The password for this user is given on the instance's page in Exosphere. Because of this additional user, anyone in our project can log into this instance, so **it is not safe to store your credentials on** (unless you fully trust everyone in our project). You can also log into it via SSH with the same `ssh ubuntu@<ip address>` form as your original instance, but with the new VM's IP address (which you can find on Exosphere).

# Basic instance access and management

### SSH access

SSH into your instance using `ssh ubuntu@<ip address>`. You can find the IP address of your instance in Exosphere, under our project/allocation, under Instances. You may need to remove the user filter that is on by default.

### Remote desktop access

To access a graphical remote desktop in a browser tab (currently only applicable to instances created via Exosphere), navigate to that instance's page in [Exosphere](https://jetstream2.exosphere.app/) and click the  "Web Desktop" button.

### Shelving and unshelving

It is **very important** that you shelve your instances when not using them, especially the larger instances. Do this via the instance's page in [Exosphere](https://jetstream2.exosphere.app/), under the Actions menu in the top right. Note that this has the same effect as powering off a computer; i.e. all unsaved work will be lost and next time you will start from a fresh boot. Unshelve your instance in the same way, but selecting Unshelve in the Actions menu.

### Resizing

Resize an instance via the Actions menu on the top right of the instance page in [Exosphere](https://jetstream2.exosphere.app/). This is super useful to enable you do do simple tasks like coding and low-compute testing with a small instance (uses less of our allocation budget) and then sizing up when necessary for large compute jobs. Note that resizing involves a reboot, so any unsaved work will be lost. The `m2.small` instance size is sufficient for code development with lightweight processing.

### More details

More details on instance access and management can be found in the [Jetstream2 documentation](https://docs.jetstream-cloud.org/), including:
- [Accessing an Exosphere Instance](https://docs.jetstream-cloud.org/ui/exo/access-instance/)
- [Instance Management Actions](https://docs.jetstream-cloud.org/ui/exo/manage/#instance-management-actions)
 

# Using instances

### `/ofo-share/`

Instances have very limited storage specific to the instance, but they are set up to mount an 8 TB shared volume at `/ofo-share/`. This is where all project data and code should be stored. For each project you work on, create (or use an existing) subfolder of `/ofo-share/` to hold the data.

#### Code repositories: development

For code development, each person should create a subfolder `/ofo-share/repos-<firstname>` to hold all their code repositories. Doing it this way (rather than everyone accessing the same code files) allows each person to work in their own branch and make their own changes that don't affect other people. The code you modify will be accessible to other people (via their own copies of the repo) when you push your commits.

In contrast to **code** development, the **data** that the repo operates on should be in a general project data folder so that everyone can access it (so we don't need multiple copies of the data on `/ofo-share/`.

#### Code repositories: production

The folder `/ofo-share/utils` is intended to hold the current public, production code (generally the most recent commit in the `main` branch) of our code libraries. Use the code here if you need to use some of our OFO functions for an analysis (as opposed to actively developing/testing them, in which case they should be in your own `repos-<firstname>` folder). We can regularly `git pull` in these repos to keep them up to date with the remote, but don't directly edit the code in this folder or push from it.

#### Temporary data

For temporary data that you don't want to store in a project's data folder, you can use a folder `/ofo-share/scratch-<firstname>` or `/ofo-share/tmp/`.

### Data transfer

For data files on cloud storage such as Box, an incredibly value command line tool is `rclone`. To set up an account, use `rclone config` and follow the instructions. Assuming you set up a Box account with the name `box_myname`, you'd transfer data with a command like: `rclone sync box_myname:projects/myproject_data/ /ofo-share/myproject_data --progress --transfers 16`.

### Jupyter Notebook / Jupyter Lab

You can get Jupyter Lab in a browser tab (accessible from anywhere on the internet) using Jupyter server on your instance. It's best if you start the server from the root of the ofo-share folder so you have easy access to all files there. Run:

```
cd /ofo-share/
/ofo-share/utils/environments/jetstream/jupyter-lab.sh
```

then copy the last URL shown in the terminal and paste it into a browser. Inside a notebook you should be able to choose different kernels (conda environments) that are configured for the user account running the server. The `base` conda environment is called `root` here. When you're done, shut down the notebook server (either from the notebook, or from the terminal by doing Control-C twice) to prevent access to the server by others. If you want a basic Jupyter notebook instead of Jupyter Lab, you can use `/ofo-share/utils/environments/jetstream/jupyter-notebook.sh`.

### RStudio

Use RStudio Server; don't use RStudio GUI via a remote desktop. RStudio Server has all the same functionality and many conveniences. First set up SSH etc. for RStudio Server using the instructions under "Getting set up", above. Then access RStudio from the browser on your local computer at `https://<ip address>`. Log in using the `ubuntu` user and the password you set up for it. The first time you access it RStudio Server via HTTPS, you will likely get a warning about an unsigned SSL certificate, but that is OK; it's the certificate installed by OFO staff and it enables a secure connection even though it's not signed. To interface with `git` for code development in RStudio, you can use the command line or use RStudio's built-in git functionality under the Git tab in the top-right pane (shows up when you've opened a project that is a git repo).

**Accessing `/ofo-share/` from the RStudio Server file browser:** The RStudio Server file browser defaults to the `~/` directory. To access a higher-level directory on the instance (and specifically the `/ofo-share/` folder, you need to click the `...` in the top  right of the file browser and enter `/` at the prompt. Then you will see all top-level directories on the instance and you can navigate to `/ofo-share/`.

### Run command line processes without staying connected

Many types of command line processes are long-running and you don't want to have to stay signed in via an SSH connection to keep them running. Examples include large `rclone` data transfers and long data processing runs. To create processes that stay running even when your SSH connection closes, one approach is to use the [`screen`](https://www.gnu.org/software/screen/manual/screen.html) tool.

In a SSH session, type `screen` and hit enter at the prompt. Now you can run commands like usual, except that if you are disconnected (e.g. you close your terminal window), they continue running. You can reconnect by starting another SSH session and typing `screen -dr`. You can also run multiple processes ("windows") within one SSH session via `screen`. To start a new one, type `Control-A C`. To toggle between that one and the original, type `Control-A Control-A`. If you create more than two, select from them by typing `Control-A Shift-"`. To close one, make it active (by selecting it from the menu that appears after typing `Control-A Shift-"`) and then type `Control-A K`.

### Use GUI software via remote desktop

Instances created via Exosphere (and eventually via CACAO, once operational) have the option of supporting a remote desktop that you access via a browser tab. To access it, navigate to the instance's page in Exosphere and then click the Web Desktop button. Most software can be started via the "Activities" menu, which you can access with the Activities button in the top right (and then searching for the software name) or via the "9 dots" button in the bottom panel. Note that as configured, the bottom panel gets hidden when software windows overlap it, in which case you have to use the "activities" button.

*QGIS:* If not in the Activities menu, it may need to be installed with `sudo apt install qgis`.

**Web browser:** Sometimes, the built-in Firefox browser (part of the JS2 featured image) doesn't work. If this occurs, there is the option of installing Chromium via the command `sudo apt install chromium-browser`.

**File browser:** There is an issue with the JS2 Ubuntu 22 featured image that causes the file browser (and other programs with similar dependencies such as Save As dialogs) to take a long time (about 20 seconds) to load. There is an issue filed [here](https://gitlab.com/exosphere/exosphere/-/issues/521) and we are waiting for them to address it.

# Metashape

The Metashape GUI is installed on the OFO dev image. It should be available in the Activities menu of the remote desktop. If it is not, you may have to run `sudo chmod ug+rwx /opt/metashape-pro -R`.

The Metashape python module is also installed, specifically in the conda environment `metashape20`. For running Metashape and the `automate-metashape` repo code from the command line, switch to the environment using `conda activate metashape20`.