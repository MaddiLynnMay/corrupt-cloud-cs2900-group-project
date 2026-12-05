# Network Security and Data Privacy Project

This project demonstrates a basic frontend and backend web application with user authentication and banking information. It uses Flask for the backend, SQLite for the database, and HTML/CSS/JavaScript for the frontend.

The project can now be run locally using Docker Compose. The original two-VM setup instructions are also included below for reference.

# Option 1: Running the Project Locally with Docker (Recommended)

This is the recommended way to run the project. You do not need to set up separate virtual machines.

## Requirements

- Docker Desktop or Docker Engine
- Docker Compose

Docker Desktop includes Docker Compose. On Linux, make sure Docker Engine and the Docker Compose plugin are installed.

## Step 1: Download the Project
Open up your computer's terminal/command line interface

Clone the repository:

```bash
git clone https://github.com/MaddiLynnMay/corrupt-cloud-cs2900-group-project.git
```

Navigate into the project folder:

```bash
cd corrupt-cloud-cs2900-group-project
```

## Step 2: Start the Application

Build and start both containers using:

```bash
docker compose up --build -d
```

This will:
- Build the Flask backend container.
- Build the Nginx frontend container.
- Connect the frontend and backend through a Docker network.
- Start both services.
- Use the included SQLite database.

## Step 3: Open the Application

Open a web browser and navigate to:

```text
http://localhost
```

The application should now be available.

You can test the program by using the following usernames and passwords
```
1.
   Username: SamwiseTheBrave
   Password: 4myOldGaff3r!
2.
   Username: IsildursHeir
   Password: Uh4vMySw0rd
3.
   Username: TheWhiteWizard
   Password: Fo0lOf4T0ok!
```

## Step 4: Stopping the Application

To stop the containers, run:

```bash
docker compose down
```

To start the application again without rebuilding:

```bash
docker compose up -d
```

## Additional Docker Commands

Check the status of the containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs
```

View backend logs only:

```bash
docker compose logs backend
```

Rebuild the containers:

```bash
docker compose up --build -d
```

**Database Persistence:** The SQLite database is mounted from the project directory into the backend container. Changes to the database are stored in `dummy_bank.db` and should remain available when containers are restarted or recreated. Keep this file when moving or backing up the project.

---

# Option 2: Original Two-VM Setup

The following instructions are for the original VirtualBox setup. This is no longer required when using Docker.

These instructions are meant to be paired with the instructional video showing how to set everything up.

## Step 1: Creating the VMs

1. Go to VirtualBox to download the application for your OS:
   https://www.virtualbox.org/wiki/Downloads

2. Download the Ubuntu Server ISO:
   https://ubuntu.com/download/server

3. Run the VirtualBox application.

4. Create a new VM by pressing the New button.
   - Name your VM. Since we start with the client VM, I recommend `dp-client`.
   - Select the Ubuntu ISO file for your ISO image.
   - Set up your unattended guest OS installation with a username and password.

5. Let the Ubuntu server finish setting up. This will take several minutes.

6. Once the server is created, log in to your account to test it.

7. Power off the VM. You can run:

   ```bash
   sudo poweroff
   ```

8. Click on the VM, go to Settings, and then Network.
   - Select Adapter 2.
   - Select the Enable Network Adapter box.
   - Attach to Host-Only Adapter.
   - Click OK and restart the VM.

## Step 2: Configuring the VMs

Unfortunately, you cannot paste into the VM until we remote in during Step 3. You will have to type the code.

1. Update the system:

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. Install SSH:

   ```bash
   sudo apt install -y openssh-server
   ```

   Check its status:

   ```bash
   sudo systemctl status ssh
   ```

3. Check that IP port 3 is visible and note the name. It should be `enp0s8`. If not, change the code in places where `enp0s8` appears to the name shown on your VM.

   ```bash
   ip a
   ```

4. Give the VM a fixed IP address.

   Create a YAML file:

   ```bash
   sudo vi /etc/netplan/60-hostonly.yaml
   ```

   VI tips: Press Esc to switch modes, press i to enter insert mode, type the code below, and then press Esc and Shift+ZZ.

   Type this in the file (the indentation matters):

   ```yaml
   network:
     version: 2
     ethernets:
       enp0s8:
         addresses: [192.168.56.10/24]
   ```

   Give the file the required permissions:

   ```bash
   sudo chmod 600 /etc/netplan/60-hostonly.yaml
   ```

   Apply the changes:

   ```bash
   sudo netplan apply
   ```

### Setting Up the Second VM

1. Shut down the first VM:

   ```bash
   sudo poweroff
   ```

2. Go to your VM in VirtualBox, right-click, and select Clone.
   - Rename the cloned VM to `dp-server`.
   - Select Full Clone.
   - Select Generate New MAC Addresses for All Network Adapters.

3. Make changes so that it is a completely unique VM.

   **Change the hostname:**

   ```bash
   sudo hostnamectl set-hostname dp-server
   ```

   **Change the Machine ID:**

   ```bash
   sudo rm /etc/machine-id
   sudo systemd-machine-id-setup
   ```

   **Change the static IP:**

   ```bash
   sudo vi /etc/netplan/60-hostonly.yaml
   ```

   Change the address from `.10` to `.11`:

   ```yaml
   network:
     version: 2
     ethernets:
       enp0s8:
         addresses: [192.168.56.11/24]
   ```

   Apply the changes:

   ```bash
   sudo netplan apply
   ```

   **Regenerate SSH host keys:**

   ```bash
   sudo rm /etc/ssh/ssh_host_*
   sudo dpkg-reconfigure openssh-server
   sudo systemctl restart ssh
   ```

## Step 3: Connecting the VMs and Sending a Test

### Remote Into the VMs

At this point, it will be easier to remote in so that you can copy code to your clipboard.

To do this:

- Ensure your VM is running.
- Open the command line on your PC.
- Run the command `ssh username@(vmip)`.
  - Example: `ssh name@192.168.56.10` (`.11` for the backend).
- Log in to your VM.

Make sure to do this for both VMs and keep them separate.

### Backend VM Server Code

Install Python and pip:

```bash
sudo apt install python3-venv python3-pip
```

Create the API directory:

```bash
mkdir ~/api && cd ~/api
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install Flask and Gunicorn:

```bash
pip install flask gunicorn
```

Create the application file:

```bash
vi app.py
```

Example file code:

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/hello")
def hello():
    return jsonify(message="Hello from the backend!")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Run the application:

```bash
python app.py
```

### Frontend VM Server Code

1. Install Nginx:

   ```bash
   sudo apt install -y nginx
   ```

2. Create an HTML test file:

   ```bash
   sudo vi /var/www/html/index.html
   ```

   Paste:

   ```html
   <h1>Frontend works</h1>
   ```

3. Modify the Nginx server block to create a proxy pass for HTTP requests:

   ```bash
   sudo nano /etc/nginx/sites-available/default
   ```

   Inside the `server { ... }` block, add this above the existing `location /` block:

   ```nginx
   location /api/ {
       proxy_pass http://192.168.56.11:5000/;
   }
   ```

4. Test and reload Nginx:

   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```

### Test the Connection

1. From the frontend VM, check that the VMs can see each other:

   ```bash
   ping -c 3 192.168.56.11
   ```

2. From the frontend VM, check that the backend answers:

   ```bash
   curl http://192.168.56.11:5000/hello
   ```

3. From your Windows browser, check that the frontend works:

   ```text
   http://192.168.56.10
   ```

4. From your Windows browser, check that the frontend can reach the backend:

   ```text
   http://192.168.56.10/api/hello
   ```

## Step 4: Setting Up Remote VS Code Access to Your VMs

This assumes you use VS Code.

1. Install the Remote-SSH extension by Microsoft.
2. Click on the Open a Remote Window button (at the very bottom left, with arrows as its icon).
3. Click Connect to Host.
4. Select Add New SSH Host.
5. SSH in using the same command as used in the terminal:

   ```bash
   ssh name@192.168.56.10
   ```

6. Select the top config file to update.
7. Click Connect, or select the host from the Connect to Host menu.
8. Let it spend some time setting up.
9. Open a folder and access the drive where we saved the code:
   - Frontend: `/var/www/`
   - Backend: `/home/<username>/api`
10. Press OK.

Now you can write code remotely using VS Code!

